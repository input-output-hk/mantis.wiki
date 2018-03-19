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