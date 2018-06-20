I.	INTRODUCTION
Blockchain technologies initially gained popularity as they were seen as a way to get rid of the intermediary and decentral- ize the system. Since then, blockchain has witnessed a growing interest from different domains and use cases. A blockchain  is a shared, distributed ledger that records transactions and is maintained by multiple nodes in the network where nodes do not trust each other. Each node holds the identical copy of   the ledger which is usually represented as a chain of blocks, with each block being a logical sequence of transactions.  Each block encloses the hash of its immediate previous block, thereby guaranteeing the immutability of ledger.
Blockchain is often hailed as a new breed of database systems, in essence being a distributed transaction processing system where the nodes are not trusted and the system needs to achieve Byzantine fault tolerance [18]. Blockchain provides
*Work done as part of undergraduate internship at IBM
1These optimizations are successfully adopted in Hyperledger Fabric v1.1

serializability, immutability, and cryptographic verifiability without a single point of trust unlike a database system; properties that have triggered blockchain adoption in a wide variety of industries.
A blockchain network can be either permissionless or per- missioned. In a permissionless network or public network such as Bitcoin [28], Ethereum [20], anyone can join the network  to perform transactions. Due to a large number of nodes in a public network, a proof-of-work consensus approach is used to order transactions and create a block. In a permissioned network, the identity of each participant is known and authen- ticated cryptographically such that blockchain can store who performed which transaction. In addition, such a network can have extensive access control mechanisms built-in to limit who can (a) read & append to ledger data, (b) issue transactions,
(c) administer participation in the blockchain network.
A permissioned network is highly suitable for enterprise applications that require authenticated participants. Each node in a permissioned network can be owned by different orga- nizations. Further, enterprise applications need complex data models and expressibility which can be supported using smart- contracts [29]. Enterprises find value in being able to integrate diverse systems without having to build a centralized solution and to bring a level of trust among untrusting parties or to bring in a trusted third-party. Trade Finance [26] and Food Safety [21] are examples of blockchain applications where participants see value in visibility advantages it offers as compared to the existing loosely coupled centralized systems.
There is a lot of concern about the performance of per- missioned blockchain platforms  and  their  ability  to  handle a huge volume of transactions at low latency. Another con- cern is the richness of language to describe the transactions. Different blockchain platforms such as Quorum [14], Corda
[25] address these concerns using different techniques derived from the distributed systems domain. Hyperledger Fabric [16] is an enterprise-grade open-source permissioned blockchain platform which has a modular design and a high degree of specifiability through trust models and pluggable components. Fabric is currently being used in many different use cases such as Global Trade Digitization [33], SecureKey [15], Everledger
[5]	and is the focus of our performance study.
Fabric consists of various components such as endorsers, ordering service, and committers. Further, it constitutes various phases in processing a transaction such as endorsement phase, ordering phase, validation and commit phase. Due to numerous






-.components and phases, Fabric provides various configurable parameters such as block size, endorsement policy, channels, state database. Hence, one of the main challenges in setting  up an efficient blockchain network  is  finding  the  right set of values for these parameters. For e.g., depending on the application and requirements, one might need to answer the following questions:
•	What should be the block size to achieve a lower latency?
•	How many channels can be created and what should be the resource allocation?
•	What types of endorsement policy is more efficient?
•	How much is the performance difference between GoLevelDB [7] and CocuhDB [2] when it is used as the



















/Client




















Endorsing Peer 1




















Endorsing Peer 2




















NSTUCommitting Peer

state database?
To answer above questions and to identify the performance bottlenecks, we perform a comprehensive empirical study of Fabric v1.0 with various configurable parameters. Specifically, our three major contributions are listed below.
1)	We conducted a comprehensive empirical study of Fabric platform by varying values assigned to the five major parameters by conducting over 1000s of experiments. As a result, we provide six guidelines on configuring these parameters to attain the maximum performance.
2)	We identified three major performance bottlenecks: (i) crypto operations, (ii) serial validation of transactions in a block, and (iii) multiple REST API calls to CouchDB.
3)	\Introduced and studied three simple optimizations2 to improve the overall performance by 16 (i.e., from 140  tps to 2250 tps) for a single channel environment.
The rest of the paper is organized as follows: §II presents the architecture of Hyperledger Fabric. §III briefly describes the goals of our study while §IV delve into the experimental setup and workload characteristics. §V and §VI present our core contributions while §VII describes related work. Finally, we conclude this paper in §VIII.