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



