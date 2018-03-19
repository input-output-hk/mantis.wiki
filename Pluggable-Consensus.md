**Heavily work in progress**

# Introduction

This document is about the design and implementation of Pluggable Consensus in Mantis. Mantis, as a standards-compliant Ethereum implementation, has implemented so far Ethash as its only consensus protocol. The new design that the document describes opens up the possibility of implementing other consensus protocols and even provides the first alternative, based on the well known Raft protocol. 

Consensus is at the heart of a a blockchain technology, such as Bitcoin, Ethereum, Cardano. Bitcoin and Ethereum are based on Proof of Work (PoW), while Cardano uses Proof of Stake (PoS). Consensus protocols such as Paxos, BFT Paxos, and Raft among others, have been at the heart of traditional distributed systems. Lately there has been a lot of research regarding the possibility of using a wide spectrum of consensus protocols from a particular blockchain technology. These efforts are commonly characterized as "Pluggable Consensus", emphasizing the possibility of using consensus protocols as pluggable components or as interchangeable services. 

# Approach and Challenges

Mantis is a mature Ethereum implementation. The possibility of pluggable consensus was not baked-in from its conception or considered so far. Naturally, any attempt would face inherent difficulties in trying to reconcile its tight architecture with the desire to extensibility.

In the following we briefly mention non-goals, goals and obstacles, and further discuss them.

## Non goals
* Re-architect the whole of Mantis.
* Tackle all of existing technical debt.
* Too much abstraction.
* Design without a supporting/concrete use-case.

## Goals
* Move progressively from _feasibility analysis_, to _proof of concept_, to a more _complete design_.
* Embrace the existing design as long as it is not an obstacle to evolution.

## Obstacles
* Existing technical debt.
* Enormous test suite (!)
* Unfamiliarity with the codebase.



# Initial progress

## Demo0

We did an initial feasibility analysis and implementation (code-named `demo0` internally), in order to understand what it would take in the first approximation. At this stage, there was no pre-existing concept of Consensus, so we had to introduce it by following Einstein's mantra: "Make it as simple as possible but no simpler". This is evident by just looking at the API surface of Consensus back then:

```scala
trait Consensus {
  def startProtocol(node: Node): Unit
  def blockHeaderValidator: BlockHeaderValidator
}
```

Only the most vital ingredients are there: abstracting over the initialization sequence, so that we could quickly implement a dummy alternative protocol, and abstracting over the validation of a block header. 

The latter signifies a very crucial property of any Consensus implementation: it is responsible for some kind of block validation, before a block can be accepted in the chain. We also took notice of an existing abstraction:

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

The next implementation (code-named `demo1` internally) fully integrated an alternative consensus protocol, namely Raft. Our approach was again economical but at the same time, as far as feature completeness is concerned, close to real-world. In the end, we demonstrated a three-node private testnet progressing by using Raft as the "regulator" of block acceptance into the blockchain. 

There was no Consensus API introduction during this round. That was intentional, as our goal was to have a running system with an alternative, real-world, consensus protocol implementation. 

# Current Design

## View from 3Km (or 10K feet)
There are a few basic principles we followed regarding the current design.

1. Keep the existing cake pattern, which is responsible for the initialization of the several Mantis components and their configuration.
2. Move validation under `Consensus`. In particular we did not investigate whether to keep some form of validation outside `Consensus`. This was partly because the `Validators` API shown above was mainly used in testing (so there was no particular reason to spend more cycles thinking about its potential uses in the pre-existing architecture) and partly because validation does make sense in the context of `Consensus`. Also, simplicity of a first approximation comes to mind.
3. Elevate `Consensus` to a major business-level entity and have `Ledger` depend on it.
4. Clearly decouple block generation from any other component and now make it solely belong to `Consensus`.
5. Decouple facilities related to block preparation and generation from `Ledger`, and promote them to standalone components. This is how `BlockPreparator` emerged, used by a `BlockGenerator` and, as a consequence, `Consensus`.
4. Avoid introducing dependency cycles. Code paths inside `Consensus` lead to code paths inside `Ledger`. Fortunately, those code paths could be diverted outside `Ledger`. This is actually related to the previous point, and one more reason to introduce the `BlockPreparator`.