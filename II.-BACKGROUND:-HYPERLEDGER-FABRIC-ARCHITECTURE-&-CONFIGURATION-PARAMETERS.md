The Hyperledger Fabric is an implementation of permissioned blockchain system which has many  unique  properties suited for enterprise-class applications. 

It can run arbitrary smart contracts (a.k.a chaincodes [1]) implemented in Go/JAVA/Nodejs language. 

It supports an application specifiable trust model for transaction validation and a pluggable consensus protocol to name a few. 

A Fabric network consists of different types of entities, peer nodes, ordering service nodes and clients, belonging to different organizations. Each of these has an identity on the network which is provided by a Membership Service Provider (MSP) [9], typically associated with an organization. All entities in the network have visibility to identities of all organizations and can verify them.

# A. Key Components in Fabric
**Peer.** A peer node executes the chaincode, which implements a user smart-contract, and maintains the ledger in a file system

_Source code is available in https://github.com/thakkarparth007/fabric_

Fig. 1. Transaction flow.

The chaincode is allowed access to the shared state  by well-defined ledger APIs. A peer is further segregated as an endorsing peer, one which has the chaincode logic and executes it to endorse a transaction or  a  committing  peer, one which does not hold the chaincode logic. Irrespective of this differentiation, both types of peer maintain the ledger. Additionally, both peers maintain the current state as StateDB in a key-value store such that chaincode can query or modify the state using the database query language.

_Endorsement Policies_. Chaincodes are written in general- purpose languages that execute on untrusted peers in the net- work. This poses multiple problems, one of non-deterministic execution and the other of trusting the results from any given peer. The endorsement policy addresses these two concerns, by specifying as part of an endorsement policy, the set of peers that need to simulate the transaction and endorse or digitally sign the execution results. Endorsement policies3 are specified as boolean expressions over network principals identities. A principal here is a member of a specific organization.

_System chaincodes._ System chaincode has the same pro- gramming model as normal user chaincodes and is built into the peer executable, unlike user chaincodes. Fabric implements various system chaincodes; the life cycle system chaincode (LSCC)—to install/instantiate/update chaincodes; the endorse- ment system chaincode (ESCC)—to endorse a transaction by digitally signing the response; the validation system chaincode (VSCC)—to validate a transaction’s endorsement signature set against the endorsement policy; the configuration system chaincode (CSCC) – to manage channel configurations.

**Channel.** Fabric introduces a concept called channel as a “private” subnet of communication between two or more peers to provide a level of  isolation.  Transactions  on  a  channel are only seen by the peer members and participants. The immutable ledger and chaincodes are on a per-channel basis. Further, the consensus is applicable on a per-channel basis, i.e., there is no defined order for transaction across channels. 

**Ordering Service.** An Ordering Service Node (OSN), participate in the consensus protocol and cuts block of transactions which is delivered to the peers by a gossip communication protocol.

_3AND(’Org1.member’, ’Org2.member’, ’Org3.member’) requests a signature from each of the three organization while OR(’Org1.member’, AND ( ’Org2.member’, ’Org3.member’ )) requests either a signature from organization 1 or two signatures, i.e., from both organization 2 & 3._

Fig. 2. Block Structure in Hyperledger Fabric v1.0

The  structure  of  a  block  in  Fabric  v1.0 is shown in Figure 2. The ordering service is modular and supports a pluggable consensus mechanism. By default, a se- rial ordering (i.e., consensus) is achieved using an underlying Kafka/Zookeeper cluster. OSNs publish transactions to kafka topics and leverages the ordered and immutable nature of records in kafka topic to generate a unique ordered sequence of transactions in a block. A block is cut, when either a maximum number of new transactions, since the last block cut, are added added or a configured timeout since the last block cut has occurred. When any one condition is satisfied, an OSN, publishes a time-to-cut marker and cut a block of all transactions message offsets since the last time-to-cut message offset. The block is then delivered to the peer nodes.

**Client.** The client application is responsible for putting together a transaction proposal as shown in Figure 2. The client submits the transaction proposal to 1-or-more peers simultaneously for collecting proposal responses with endorse- ments to satisfy the endorsement policy. It then broadcasts  the transaction to the orderer to be included into a block and delivered to all peers for validation and commit. In Fabric v1.0, the onus is on the client to ensure that the transaction is well-formed and satisfies the endorsement policies.

# B. Transaction Flow in Hyperledger Fabric
Unlike other Blockchain network which employ an order- execute [32] transaction model, the Fabric employs a simulate-order-validate & commit model. Figure 1 depicts the trans- action flow which involves 3 steps, 1) Endorsement Phase – simulating the transaction on selective peers and collecting the state changes; 2) Ordering Phase – ordering the transactions through a consensus protocol; and 3) Validation Phase – vali- dation followed by commit to ledger. Before transactions can be submitted on Fabric, the network needs to be bootstrapped with participating organizations, their MSPs and  identities  for peers. First, a channel is created on the orderer network with respective organization MSPs. Second, peers of each organization join the channel and initializes the ledger. Finally, the required chaincodes are installed on the channel.


**Endorsement Phase.** A client application using the Fabric SDK [8], [6], [10], constructs a transaction proposal to invoke a chaincode function which in-turn will perform read and/or write operations on the ledger state. The proposal is signed with the client’s credentials and the client sends it to 1-or-more endorsing peers simultaneously. The endorsement policy for the chaincode dictates the organization peers the client needs to send the proposal to for simulation.
First, each endorsing peer verifies that the submitter is authorized to invoke transactions on the channel. Second, the peer executes the chaincode, which can access the current ledger state on peer. The transaction results include response value, read-set and write-set. All reads read the current state  of ledger, but all writes are intercepted and modify a private transaction workspace. Third, the endorsing peer calls a system chaincode called ESCC which signs this transaction response with peer’s identity and replies back to client with proposal response. Finally, the client inspects the proposal response to verify that it bears the signature of the peer. The client collects enough proposal response from different peers, verifies that the endorsements are same. Since each peer could have executed the transaction at different height in the blockchain, it is possible that the proposal response differs. In such cases, the client has to re-submit the proposal to other peers, to obtain sufficient matching responses.


**Ordering Phase.** The client broadcasts a well-formed trans- action message to the Ordering Service. The transaction will contain the read-write sets, the endorsing peer signatures and the Channel ID. The ordering service does not need to inspect the contents of the transaction to perform its operation. It receives transactions from different clients for various channels and enqueues them on a per-channel basis. It creates blocks of transactions per channel, sign the block with its identity and delivers them to peers using gossip messaging protocol.

**Validation Phase.** All peers, both endorsing and committing peers on a channel receive blocks from the network. The peer first verifies the Orderer’s signature on the block. Each valid block is decoded and all transactions in a block goes through VSCC validation first before performing MVCC validation.
VSCC Validation. A Validation system chaincode evaluates endorsements in the transaction against the endorsement policy specified for the chaincode. If the endorsement policy is not satisfied, then that transaction is marked invalid.
MVCC Validation. As the name implies, the Multi-Version Concurrency Control [30] check ensures that the versions of keys read by a transaction during the endorsement phase are same as their current state in the local ledger  at  commit  time. This is similar  to  a  read-write  conflict  check  done  for concurrency control, and is  performed  sequentially  on  all the valid transactions in the block (as marked by VSCC validation). If the read-set versions do not match, denoting that a concurrent previous (as-in earlier in this block or before) transaction modified the data read  and  was  since  (it’s endorsement) successfully committed, the transaction is marked invalid. To ensure that no phantom reads occur, for range queries, the query is re-executed and compares the hashes of results (which is also stored as part of read-set captured during endorsement).

**Ledger Update Phase.** As the last step of transaction processing, the ledger is updated by appending the block to the local ledger. The StateDB, which holds the current state of all keys is updated with the write-sets of valid transactions (as marked by MVCC validation). These updates to the StateDB are performed atomically for a block of transactions and applies the updates to bring the StateDB to the state after all transaction in the block have been processed.

# C. Configuration Parameters
Our goal is to study the performance of Fabric under various conditions to understand how choices of different facets of the system affect performance. However, the parameter space is wide and we limit our choices to comprehensively cover a few components and look widely at other aspects of the system   so that we can identify interplay of component level choices. To this end, we choose to understand and characterize the overall performance primarily from a peer’s perspective. More specifically, we keep the Orderer, Gossip (physical network) etc. static so that it does not affect our experiments and observations. Next, we describe the five parameters considered in this study and their significance.

1) Block Size. Transactions are batched at the orderer and delivered as a block to peers using a gossip protocol. Each peer processes one block at a time. Cryptographic processing like orderer signature verification is done per-block unlike transaction endorsement signatures verification, which is per- transaction. Varying blocksize also brings in the throughput-vs-latency tradeoff and for a better picture, we study it in conjunction with the transaction arrival rate.

2)	Endorsement Policy. An endorsement policy dictates how many executions of a transaction and signing need to hap- pen before a transaction request can be submitted to the orderer so that the transaction can pass the VSCC validation phase at peers. The VSCC validation of a transaction’ endorsements require evaluation of endorsement policy expression against the collected endorsements and checking for satisfiability [24], which is NP-Complete. Additionally, a check includes verifying that the identity and its signature. The complexity  of the endorsement policy will affect resources and the time taken to collect and evaluate it.
3)	Channel. Channels isolate transactions from one another. Transactions submitted to different channels are ordered, delivered and processed independent of each other, albeit on same peers. 



Fig. 3. Experimental Setup

Channels bring inherent parallelism to various aspects of transaction processing in the Fabric. While number of channels to use, and what channels to transact on is determined by the application and participant combinatorics, it has significant implications on platform performance and scalability.

4) Resource Allocation. Peers run CPU-intensive signature computation and verification routines as part of system chain- codes. User chaincodes executed by endorsing peers during transaction simulation add to this mix. We vary the number of CPU cores on peer nodes to study its effect. While network characteristics are important, we assume a datacenter or high bandwidth network with very low latency for this study.

5) Ledger Database. Fabric supports two alternatives for key-value store, CouchDB [2] and GoLevelDB [7] to maintain the current state. Both are key-value stores, while GoLevelDB is an embedded database, CouchDB uses a client-server model (accessed using REST API over a secure HTTP) and supports document/JSON data-model.
