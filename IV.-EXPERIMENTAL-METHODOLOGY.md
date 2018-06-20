We study the throughput and latency as the primary perfor- mance metrics for Fabric. Throughput is the rate at which transactions are committed to ledger. Latency is the time taken from application sending the transaction proposal to the transaction commit and is made up of the following latencies:

TABLE I
DEFAULT CONFIGURATION FOR ALL EXPERIMENTS UNLESS SPECIFIED OTHERWISE.

TABLE II
CONFIGURATION TO IDENTIFY THE IMPACT OF BLOCK SIZE AND TRANSACTION ARRIVAL RATE.



 


  ¡


¨ ©
ª«¬­


•	Endorsement latency – the time taken for the client to collect all proposal responses along with the endorsements.
•	Broadcast latency – the time delay between client submit- ting to orderer and orderer acknowledges the client.
•	Commit latency – the time taken for the peer to validate and commit the transaction.



140


120


®100


80


60


40


20


0


Throughput (block size: 10)   	 Throughput (block size: 30) Throughput (block size: 50)   	
Throughput (block size: 100)   	 Latency (block size: 10) Latency (block size: 30) Latency (block size: 50)
Latency (block size: 100)















25	50	75	100	125	150	175
Transaction Arrival Rate (tps)


¯°100000







±²10000







1000







100

•	Ordering latency – the time transaction spent on the order- ing service. As the performance of ordering service is not studied in this work, we are not presenting this latency.
Further, we define the following three latency at block level:
•	VSCC validation latency – the time taken to validate all transactions’ endorsement signature set (in a block) against the endorsement policy.
•	MVCC validation latency  –  the  time  taken  to  validate all transactions in a block by employing multi-version concurrency control as described in §II-B.
•	Ledger update latency – the time taken to update the state database with write-set of all valid transactions in a block. Since one of the major goal of this work is to identify performance bottlenecks, our load generator4 spans multiple clients each stresses the system by continuously generating transactions instead of following a distribution model (say, Poisson). Each client also sends proposal requests in parallel and collates endorsements. The transactions are submitted asynchronously to achieve the specified rate without waiting for commits. However, the benchmark framework tracks com- mit using our tools named fetch-block5 to calculate throughput and latency. Further, we instrumented the Fabric source code to collect fine-grained latency such as MVCC latency and others latencies. For multi-channel experiments, all organizations and all its peers join the channel. While other combinations are
possible, we believe our approach will stress test the system.
A. Setup and Workloads
Our test Fabric network consists of 4 organizations, each with 2 endorsing peers for a total of 8 peer nodes as depicted in Figure 3. There is 1 orderer node with a kafka-zookeeper cluster backing it. All nodes and kafka-zookeeper run on the x86 64 virtual machines in a IBM SoftLayer Datacenter. Each virtual machine is allocated 32 vCPUs of Intel(R) Xeon(R) CPU E5-2683 v3 @ 2.00GHz and 32 GB of memory. The three powerful client machines used to generate load was allocated with 56 vCPUs and 128 GB memory. Nodes are connected to the 3 Gbps Datacenter network.
4https://github.com/thakkarparth007/fabric-load-gen
5https://github.com/cendhu/fetch-block

Fig. 4. Impact of the block size and transaction arrival rate on performance.

In the lack of standard benchmarks for Blockchain, we built our own benchmarks by surveying around 12 internal customer solutions built on Fabric for diverse use cases. We identified common defining patterns, data models, and requirements across the board. One of the recurrent pattern is for each chaincode invocation to operate on exactly one asset or unit of data with the identifier being passed to it. The query logic is done by higher level application layers, often without querying blockchain data. This pattern is modelled as simple write- only transactions (1w, 3w and 5w - denoting number of keys written) in our benchmark. Another common pattern is for a chaincode to read-and-write a small set of keys, like read a JSON document, update a field and write it back. We model these as read-writes of 1, 3 and 5 keys. As we have modeled our benchmark to imitate real world blockchain applications in production, we have not considered other macro benchmarks.Parameters	Values
Number of Channels	1
Transaction Complexity

	1 KV write (1-w) of size 20 bytes


StateDB Database	GoLevelDB
Peer Resources	32 vCPUs, 3 Gbps link
Endorsement	Policy	OR [AND(a ,b, c), AND(a, b, d), AND(b,
AND/OR	c, d), AND(a, c, d)]
Block Size	30 transactions per block
Block Timeout	1 second
Parameters	Values
Tx. Arrival Rate

	25, 50, 75, 100, 125, 150, 175 (tps)


Block Size	10, 30, 50, 100 (#tx)
