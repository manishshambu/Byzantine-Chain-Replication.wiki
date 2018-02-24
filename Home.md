# Building Reliable and Practical Byzantine Chain Replication Protocols

Manish Shambu and Amith Gopal,
Department of Computer Science,
University of Colorado,
Boulder, Colorado, USA - 80302,
mash3503@colorado.edu,
amith.gopal@colorado.edu.


## Abstract
Byzantine failures are defined as arbitrary, unpredictable failures of a process from its assumed behavior based on the algorithm it is supposed to execute. To address and mitigate the Byzantine failures, designing chain replication protocols is the way to go which detects and addresses the Byzantine failures. Chain Replication is a special primary backup system in which the servers are linearly ordered to form a chain with the primary at the end.
## 1.	Motivation
We believe that Traditional Byzantine fault tolerant algorithms will be increasingly important in the future because malicious attacks and software errors are increasingly common and can cause faulty nodes to exhibit arbitrary behavior. 

Traditional Byzantine fault tolerant Machines require 3f + 1 replicas. This is too costly for an organization to implement such protocols. Encryption pushes up the computing or CPU costs. Some protocols make complex assumptions which makes it very hard to implement and debug. Existing chain replication protocols require accurate failure detection.

In order to detect and tolerate the Byzantine failures and overcome the problems that the traditional chain replication protocols pose, we intend to develop an easily reconfigurable Chain Replication protocol called Shuttle which requires only 2f + 1 replicas and does not require accurate failure detection.

Asynchronous Distributed Systems are more suitable for real world scenarios since it does not make any assumptions about time and order of event sin distributed systems. Considering deploying a scalable and most robust fault tolerant system, we present protocols for an Asynchronous Systems.
 
Today's block chain technology requires Byzantine fault tolerant protocols to be more Robust and Durable.  The main goals of our Byzantine fault tolerant system would be Integrity, Confidentiality and Availability.

## 2. Related Work
Google's File System is a large-scale cluster based reliable file system intended for applications similar to those motivating the inventions of chain replication. But in GFS, concurrent over writes are not serialized and read operations are not synchronized with read operations.

State machine replication involves costly operations in maintaining state. Making the machines independent or stateless gives a lot of robustness to a system, when it encounters failures and recovers back. 

BChain-3 and BChain-5 protocols require 3f +1 and 5f+1 replicas. Respectively to tolerate f fault tolerant machines. BChain uses chain replication while faulty replicas are diagnosed and eventually reconfigured. ByzID used intrusion detection methods to build a Byzantine failure detector. Faulty replicas are detected immediately and performance attack can be perfectly handled. 

Byzantine chain replication employs a centralized trusted computing base to tolerate Byzantine failures. 

## 3. Design Architecture
![](https://github.com/manishshambu/Byzantine-Chain-Replication/blob/master/Support%20Process%20-%20Support%20Process.png)


The architecture and design to counter the Byzantine fault is similar to the above figure. Our basic idea is to establish safety and liveness properties in a distributed system. There exists a configuration service engine which creates a replicated chain initially. This initial replicated chain will be in the active state wherein all the replicas/objects are running. Once there is a faulty replica, the chain becomes immutable and now the configuration service switches to a different configuration which has an ordered set of replicas within it. This continues to happen, until there is a configuration which has all the correct replicas which satisfies the liveness property.

## 4. Implementation

We plan to create multiple AWS instances (2f + 1) and will replicate a configuration in a chain. This can support f Byzantine fault machines. For a system to be Byzantine, it should make faulty updates with faulty signatures in the configuration. We will programmatically make f systems Byzantine and will evaluate how the Shuttle protocol recovers the system from Byzantine failure.
The design mentioned in the above section is a generic design of any chain replication protocol. Some disadvantages of most of the chain replication protocols is the amount of overhead which is caused on the Configuration service when there is a configuration change request.
We will try to solve this using Shuttle protocol. The basic idea of a shuttle protocol is to increase the efficiency and the latency by having minimum number of replicas and make the reconfiguration process fast.
Given below is a brief overview of the operations involved in the Shuttle protocol which are not a part of any other chain replication protocol.
a. A client sends a request to all the replicas in case there is a timeout and does not receive a reply.
b. Each replica computes the result and logs it as a result proof in its history.
c. When a client sends a request to all the replicas, there will be a communication between the replicas in an unordered fashion contrary to the head to tail direction.

d. There is a reverse sending of messages from tail to the head where all the result proofs are sent back from the tail to the head.
e. The above process is called the caching process which is done for the client to get the result when he does not receive a reply from the tail.
The above steps are unique to the Shuttle protocol. These operations will be handled using the concept of objects, order statements (request as saved by the replica), result proof (result as saved by the replica) and state transitions. It also involves transitions between one configuration to the other with all the history updated in the latest configuration.

## 5. Evaluation
We evaluate our system by comparing the simplicity of our Shuttle System with that of hBFT, BChain, ByzID and others. We also compare the speed of our system with that of the un-replicated system and capture the results.

## 6. References
_a. Chain Replication for Supporting High Throughput and Availability. (Robert van Renesse and Fred B Schneider_

_b. hBFT: Speculative Byzantine Fault Tolerance With Minimum Cost. Sisi Duan, Sean Peisert, and Karl Levitt. IEEE Transactions on Dependable and Secure_
_Computing (TDSC), March 2014._

_c. BChain: Byzantine Replication with High Throughput and Embedded Reconfiguration. Sisi Duan, Karl Levitt, Sean Peisert, and Haibin Zhang. Proceedings of the 18th International Conference on Principles of Distributed Systems (OPODIS), to appear, 2014_

_d. Byzantine Fault Tolerance from Intrusion Detection. Sisi Duan, Karl Levitt, Hein Meling, Sean Peisert, and Haibin Zhang. To appear in Proceedings of the 33rd IEEE International Symposium on Reliable Distributed Systems (SRDS), pp. 253–264, 2014_

_e. P2S: A Fault-Tolerant Publish/Subscribe Infrastructure. Tiancheng Change, Sisi Duan, Hein Meling, Sean Peisert, and Haibin Zhang. Proceedings of the 8th ACM International Conference on Distributed Event Based Systems (DEBS), pp. 189-197, 2014._


