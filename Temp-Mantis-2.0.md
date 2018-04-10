
# Purpose 
This document outlines Mantis 2.0 
# Summary
Mantis 2.0 is expected to ship in Q4 2018. It will build on Daedalus Mantis 1.1. Mantis 2.0 will not ship with the Daedalus wallet integrated into the installer binary, it will ship as node software targeting Linux. To use the Daedalus wallet with the Mantis node will be possible with a little configuration depending on the version of Daedalus wallet. 
The two main sources of development workload are the new ECIPs the community agrees to support (ie ECIPs not initiated by IOHK) and IOHK driven features. Some of the community ECIPs will be copies of the ETH EIPS.

The codebase for Mantis 2.0 will also include the IELE release branch which includes the "pluggable consensus" functionality. Whether the IELE branch maintains it's own release cycle remains to be seen.
 
# List and schedule of 2018 ECIPs
**TBD by PM**

# Mantis 2.0 Improvements
## Checkpoints

Today clients trust a genesis block to begin the chain of trust. Each following block must be a provable descendant of the previous all the way to the genesis block, however the genesis block itself remains unchallenged. The client writers take that block (and all the premined accounts) as correct and if it produces a state trie identical to existing clients it is considered ‘valid’. As the blockchain grows it becomes increasingly unwieldy for clients to download all blocks since the genesis block and this is not sustainable. 

Thinking about downloading a new client and joining the network, the downloader has already made a decision to trust the authors code based (at best) on a signature of the checksum of the release. The new client is more often than not Not interested in everything that happened since the dawn of time (Genesis) as they have not yet started using the blockchain. Are they any less secure for starting their download based on a signed hash of the state trie root from the recent past? From there they can download the state trie and all the blocks and walk forward with same guarantees they got from the original Genesis. Note that instead of or as well as the client authors signing a checkpoint block, the seed nodes could also provide signatures of the state hash on request.

This solves two problems, new client synchronization and secondly use of disk space. 

_Note even if checkpoints cannot be implemented for the main chain due to a lack of consensus they could still make sense in the context of multi ledger support as described below. _


## Multi Smart Ledger Support

Today ETC blockchain applications have a single in band channel of communication - accounts and their state. Every single node has an identical copy of the sate for each checkpoint or block. This reflects the identity less philosophy of an ETC node. It is simply yet another worker bee dedicating resources to support the great world computer. Should ten nodes fail, ten more carbon copies take their place. But even today this is not quite the whole story. 

Nodes have a weak identity (the enode uri) based on a key pair and their IP details that allows peers to identify them and, for example, blacklist them. 

When a blockchain based application is created the code time complexity and expense is in creating the contract and the runtime expense is in executing the contract so these are both minimized. On top of which, applications orchestrate ancillary services to achieve their goals, these applications could leverage some of the services supplied by a node (distribution, replication, checkpoints) but would not benefit from being smart contracts on the global block chain. How to allow distributed application builders to leverage the services inherent in the mantis node without burdening the global computer and paying the expense? 

Multi Ledger Support allows application builders to leverage the secure communication and replication services that exist in the node and build on top of the global ledger. 

### How would it work?

Mantis nodes support an extra network message allowing them to inventory the ledgers their peers support. This leverages the existing peer discovery process to create application level subnets. 

For example Node A supports the global ledger (G) and two other ledgers S1 and S2. Furthermore Node B supports G, S2 and S3 and Node C supports G, S1 and S3. 

A, B and C are in the network supporting ledger G 
A and C     are in the network supporting ledger  S1
A and B     are in the network supporting ledger  S2
B and C     are in the network supporting ledger  S3

From ETC forum (Cody)
`As a network participant, I would like the ability to easily form ETC compliant side chains between known peers. Ie: Peer A and Peer B(…Peer N), all being participants of mainnet, are able to open a private channel with private contracts. Transactions can occur between member peers as needed with anchor points of sidechannel attested to mainnet.`

Mantis nodes piggy back on the peer discovery scheme to synchronize multiple ledgers. 
They send an of 'Inv' message to their peers which reply with the extra ledgers they support. 
If two peers both support the same ledger they open a new connection and begin to synchronize it among themselves. 

Transactions in the secondary ledgers may depend on state in the primary ledger. 

Note that a secondary ledger does not have to clone the primary ETC ledger as it has different goals, ie it could use the EVM but it may use hand made contracts in scala (as long as those contracts are deterministic).

It may not need a consensus algorithm beyond simple leader fail over and signatures. The feature hiding here is that while we have support for pluggable consensus this implies a consensus algorithim for each ledger.  

This scheme could be altered to support store and forward whereby a peer accepts messages from peers involved in a particular sub ledger (how to prevent spam?)and stores it until either the correct peer with the correct enode takes it or the gas expires. 

How would it deploy?
A jar containing the ledger interface code and any supporting REST API is dropped into a certain folder and config change is made to wire up the id of the new ledger to the framework, then restart the node.

Required - ECIPs, probably None.

## Message Store 
Using VMs as a shared resource goes hand in hand with using message pick up and delivery. A client pays one or several nodes a price in ETC to store a message addressed to a particular node or using any valid address. The message Tx contains the amount and the expected rate so that it knows how long it expects the message to be stored for. The node must reject if the rate is greater than what the client expects. There is an element of trust here in that there is no proof that the node held onto the message for the paid for the duration. 

The messages for a particular address can be claimed only by proof of access to the private key. Messages for a plain text identifier are just stored a la bulletin board. 

## Scheduling (tentative)     
A client can create a transaction that makes a call at a future block height? :thinking: Those txs could be kept indexed by blockheight and an attempt made to 'fire' the txs that correspond to that hieight. Could a tx be kept in binary format until it's block height came up? Is that a security risk? If the account nonce didn't match the scheduled tx failed. 

Note - this document doesn't quite stand alone and should be discussed with the author (at least) 
