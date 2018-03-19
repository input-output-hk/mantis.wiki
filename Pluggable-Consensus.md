# Introduction
**Heavily work in progress**

This document is about the design and implementation of Pluggable Consensus in Mantis. Mantis, as a standards-compliant Ethereum implementation, has implemented so far Ethash as its only consensus protocol. The new design that the document describes opens up the possibility of implementing other consensus protocols and even provides the first alternative, based on the well known Raft protocol. 

Consensus is at the heart of a a blockchain technology, such as Bitcoin, Ethereum, Cardano. Bitcoin and Ethereum are based on Proof of Work (PoW), while Cardano uses Proof of Stake (PoS). Consensus protocols such as Paxos, BFT Paxos, and Raft among others, have been at the heart of traditional distirbuted systems. Lately there has been a lot of research regarding the possibility of using a wide spectrum of consensus protocols from a particular blockchain technology. These efforts are commonly characterized as "Pluggable Consensus", emphasizing the possibility of using consensus protocols as pluggable components or as interchangeable services. 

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

