**Heavily work in progress**

# Introduction

This document is about the design and implementation of Pluggable Consensus in Mantis. Mantis, as a standards-compliant Ethereum solution, has implemented so far Ethash as its only consensus protocol. The new design that the document describes opens up the possibility of implementing other consensus protocols and even provides the first alternative, based on the well known Raft protocol. 

Consensus is at the heart of a a blockchain technology, such as Bitcoin, Ethereum, Cardano. Bitcoin and Ethereum are based on Proof of Work (PoW), while Cardano uses Proof of Stake (PoS). Consensus protocols such as Paxos, BFT Paxos, and Raft among others, have been at the heart of traditional distributed systems. Lately there has been a lot of research regarding the possibility of using a wide spectrum of consensus protocols from a particular blockchain technology. These efforts are commonly characterized as "Pluggable Consensus", emphasizing the possibility of using consensus protocols as pluggable components or as interchangeable services. 

# Approach and Challenges

Mantis is a mature Ethereum implementation. The possibility of pluggable consensus was not baked-in from its conception or considered so far. Naturally, any attempt would face inherent difficulties in trying to reconcile its tight architecture with the desire to extensibility.

In the following we briefly mention *non-goals*, *goals* and *obstacles*, and further discuss them in the rest of the document.

## Non goals
* Re-architect the whole of Mantis.
* Tackle all of existing technical debt.
* Too much abstraction.
* Design without a supporting/concrete use-case.

## Goals
* Move progressively from _feasibility analysis_, to _proof of concept_, to a more _complete design_.
* Embrace the existing Mantis architecture as long as it is not an obstacle to evolution.

## Obstacles
* Existing technical debt.
* Huge test suite (!)
* Unfamiliarity with the codebase.
* Working in parallel with other developments, leading to merge conflicts  and re-refactoring.



# Initial progress

## Demo0

We did an initial feasibility analysis and implementation (code-named `demo0` internally), in order to understand what it would take in the first approximation. At this stage, there was no pre-existing concept of *consensus*, so we had to introduce it by following Einstein's mantra:

> Make it as simple as possible but no simpler.

This is evident by just looking at the API surface of `Consensus` back then:

```scala
trait Consensus {
  def startProtocol(node: Node): Unit
  def blockHeaderValidator: BlockHeaderValidator
}
```

Only the most vital ingredients are there: abstracting over the initialization sequence, so that we could quickly implement a dummy alternative protocol, and abstracting over the validation of a block header. 

The latter signifies a very crucial property of any `Consensus` implementation: it is responsible for some kind of block validation, before a block can be accepted in the chain. We also took notice of an existing abstraction:

```scala
trait Validators {
  val blockValidator: BlockValidator
  val blockHeaderValidator: BlockHeaderValidator
  val ommersValidator: OmmersValidator
  val signedTransactionValidator: SignedTransactionValidator
}
```

where a `BlockHeaderValidator` normally resides. The following figure gives an idea of those changes:

![](img/pluggable-consensus-commit-1.png)

## Demo1

The subsequent effort (code-named `demo1` internally) fully integrated an alternative consensus protocol, namely Raft. Our approach was again economical but at the same time, as far as feature completeness is concerned, close to real-world. In the end, we demonstrated a three-node private testnet progressing by using Raft as the "regulator" of block acceptance into the blockchain. 

There was no additional `Consensus` API introduction during this round. That was intentional, as our goal was to have a running system with an alternative, real-world, consensus protocol implementation. 

# Current Design

## View from 3Km (or 10K feet)
There are a few basic principles we followed regarding the current design.

* Keep the existing cake pattern, which is responsible for the initialization of the several Mantis components and their configuration. This decision is about being pragmatic. We decided that re-architecting how the several Mantis components are wired together was out of scope.

* Move validation under `Consensus`. In particular we did not investigate whether to keep some form of validation outside `Consensus`. This was partly because the `Validators` API shown above was mainly used in testing (so there was no particular reason to spend more cycles thinking about its potential uses in the pre-existing architecture) and partly because validation does make sense in the context of `Consensus`. Also, simplicity of a first approximation comes to mind.

* Elevate `Consensus` to a major business-level entity and have `Ledger` depend on it.

* Clearly decouple block generation from any other component and now make it solely belong to `Consensus`.

* Decouple facilities related to block preparation and generation from `Ledger`, and promote them to standalone components. This is how `BlockPreparator` emerged, used by a `BlockGenerator` and, as a consequence, `Consensus`.

* Avoid introducing dependency cycles. Code paths inside `Consensus` would lead to code paths inside `Ledger`, which under the aforementioned decision to have `Ledger` depend on `Consensus` would create a cycle. We diverted those code paths outside `Ledger`. This is actually related to the previous point, and one more reason to introduce the `BlockPreparator`.

* Envision a more modularized Mantis code-base. The above avoidance of dependency cycles is highly relevant.

* Provide facilities that embrace the full set of the current Mantis test suites. In particular, several key interfaces are specialized, so as to provide API that the tests require. This is done in a disciplined way, trying to keep a balance among the following:
  * Making the tests work.
  * Have the tests embrace the new design, wherever this is possible.
  * Still keep a reasonable API that does not look ad-hoc.

## Organization

The consensus-related contributions reside under package `io.iohk.ethereum.consensus`. We currently have two consensus implementations:

1. Ethash, under package `io.iohk.ethereum.consensus.ethash`.
2. Raft, based on the [atomix](https://atomix.io) libraries, under package `io.iohk.ethereum.consensus.atomixraft`.

Each protocol implementation is enumerated in `io.iohk.ethereum.consensus.Protocol` and the actual implementation is a class implementing `io.iohk.ethereum.consensus.Consensus`.

There are two special sub-packages of `io.iohk.ethereum.consensus`:

1. `blocks` models the block generation process. Its main API is in the `BlockGenerator` interface.
2. `validators` models the block validation that a consensus protocol implements. Its main API is in the `Validators` interface, which provides a set of more specific validators:
    * `BlockValidator`
    * `BlockHeaderValidator`
    * `SignedTransactionValidator`

A particular consensus implementation is expected to provide their own `block`-related or `validators`-related functionality in respective sub-packages. For example, in Ethash we extend the `Validators` interface in order to also provide an `OmmersValidator`:

```scala
package io.iohk.ethereum.consensus.ethash.validators

import io.iohk.ethereum.consensus.validators.Validators

trait EthashValidators extends Validators {
  def ommersValidator: OmmersValidator
}
```

## Configuration

We have introduced the `mantis.consensus` key in `application.conf` for generic, consensus-related configuration. This is mainly populated with members of `mantis.mining` that had a more general applicability to other consensus implementations as well. The Ethash-specific configuration is now under `mantis.ethash` (effectively renaming `mantis.mining` to it) and the Raft-specific configuration is now under `mantis.atomix-raft`.

## Initialization

Now that Ethash is out of the way as the sole implementation inside Mantis, the instantiation of pluggable `Consensus` is done based on configuration. The value of the configuration key `mantis.consensus.protocol` indicates which `Consensus` we want Mantis to run under. Currently, there are two possible values:

  1. `ethash` and
  2. `atomix-raft`.

The logic to instantiate the protocol implementation is in the companion object of `io.iohk.ethereum.consensus.ConsensusConfig` and, adhering to the cake pattern, we also provide a `io.iohk.ethereum.consensus.ConsensusConfigBuilder`.

In order to provide a default implementation of a `io.iohk.ethereum.nodebuilder.Node`, class `io.iohk.ethereum.nodebuilder.StdNode` instantiates a Mantis node, also gathering the initialization sequence in an appropriately named `start()` method:

```scala
def start(): Unit = {
  loadGenesisData()
  startPeerManager()
  startServer()
  startDiscoveryListener()
  startSyncController()
  startConsensus()
  startDiscoveryManager()
  startJsonRpcServer()
}
```

This, in effect, leads to a very thin main `Mantis` class:

```scala
package io.iohk.ethereum

import io.iohk.ethereum.nodebuilder.StdNode

object Mantis {
  def main(args: Array[String]): Unit = {
    val node = new StdNode
    node.start()
  }
}
```

## APIs
### `Consensus`
The fundamental API is provided by `io.iohk.ethereum.consensus.Consensus`. Apart from the initialization and shutdown sequence, its main concerns are block preparation, generation and validation, and they are all delegated to respective services. For consensus protocols that adhere to the idea of _mining_, we expect that they provide and manage the life cycle of _miners_ and related entities in a way that is transparent to the rest of Mantis.

Although mining is a characteristic of Proof of Work, for reasons of loose analogy and laziness we have kept the same terminology for Raft, but of course the intention is to interpret it more freely. Mining per se does not exist in traditional distributed systems consensus protocols.

We can think of the whole process of moving the blockchain forward as that of an "assembly line" of transaction generation and collection, block generation and validation, and subsequent acceptance of the next block in the blockchain. Providing a full separation of responsibilities based on the aforementioned principle was out of the scope of the current effort. Yet, the introduction of `Consensus` in its current form and the architectural changes in Mantis that came as a consequence, are an initial step in separating concerns.

Our process in designing the current form of `Consensus` has been use-case driven, serving a two-fold purpose: a) we needed to accommodate a specific, non-trivial, non-PoW consensus protocol and b) by making part of the Mantis design more open to related future contributions. 

### `Validators`
The idea of validators pre-existed and, as a standalone interface, it was mainly used under the test suites. Since validation is a primary concern of any consensus protocol, we adapted `io.iohk.ethereum.consensus.validators.Validators` to be provided by `Consensus`. Refining the validation use-cases and API was out of scope of this effort, since just adapting the whole code-base to the new scheme of consensus-provided validation was already a non-negligible effort.    

### `BlockGenerator`
Block generation, pre-existing as a standalone facility but only in the context of PoW, is now generalized by a proper `io.iohk.ethereum.consensus.blocks.BlockGenerator` interface. Each `Consensus` implementation is expected to provide their own `BlockGenerator`. Since the idea of `ommers` is only present in a PoW setting, we generalize it accordingly in a type-safe way.

### `Ledger`

`io.iohk.ethereum.ledger.Ledger` now fundamentally depends on `Consensus` for a lot of its functionality. As an example, the implementation of `importBlock` properly delegates to `Consensus` for the relevant block validation "_before execution_", leading to a validation-free `Ledger`.  

### `BlockPreparator`
Continuing the effort to separate concerns between `Consensus` and `Ledger`, and tackling some pre-existing technical debt, we extracted a substantial chunk of `Ledger`-provided behavior into `io.iohk.ethereum.ledger.BlockPreparator`. It is a helper class to which we now just delegate in several places inside `Ledger`, in order to avoid a more massive refactoring. It is also used by the default implementation `BlockGenerator`. Currently, `BlockPreparator` is a class but future refactoring can lead to a proper interface. The existing approach is a minimal first approximation that:

 * avoids a dependency cycle between `Ledger` and `Consensus`, and
 * provides behavioral decoupling,

without inflicting extra refactoring burden. 


## Testing
Mantis comes with substantial number of unit tests: currently more than a thousand. A huge amount of time was spent in order to have the tests a) *compile* and b) *run successfully*, under the re-design of several parts and the introduction of others.

For the most part, we could adapt the setup of test suites to the new APIs and in the process we had to introduce new, tests-specific APIs. For example, `Consensus` is accompanied by its testing counterpart, a `TestConsensus` interface, which provides ways to override specific behavioral parts either used inside or provided by `Consensus`. Whenever we need to instantiate an adhoc version of the latter in a test suite, we specifically designate the `Consensus` type to be that of `TestConsensus`. In order for this scheme to work, we expect that all implementations of `Consensus` also implement its testing counterpart.

Similar reasons lead to the introduction of `TestBlockGenerator`.

## PoW-bound functionality
Ethereum defines functionality that is bound to PoW, such as the `eth_submithashrate` JSON RPC call. In order to accommodate such use-cases, we provide the following facility (currently an extension method):

```scala
/**
  * There are APIs that expect that the standard Ethash consensus
  * is running and so depend on either its configuration or general
  * PoW semantics. This is a method that can handle such cases via
  * a respective if/then/else construct:
  * 
  * If we run under `EthashConsensus`:
  *    then the `_then` function is called,
  *    else the `_else` value is computed.
  */
def ifEthash[A](_then: EthashConsensus => A)(_else: => A): A =
  consensus match {
    case ethash: EthashConsensus => _then(ethash)
    case _ => _else
  }
```

Providing an exhaustive list and respective handling of such functionality is out of scope of the current effort. Nevertheless, we took care of obvious cases that came up during refactoring.
