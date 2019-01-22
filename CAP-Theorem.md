*  > **CAP Theorem**
      
    A quick read about CAP - http://ksat.me/a-plain-english-introduction-to-cap-theorem/

     CAP Theorem states that at given point of time one system can achieve either of two (from Consistency , Availability , Partition tolerance) .

     **Partition Tolerance**
     
     This states that the system continues to run, despite the number of messages being delayed 
     by the network between nodes. A system that is partition-tolerant can sustain any amount of network failure 
     that doesn’t result in a failure of the entire network. Data records are sufficiently replicated across 
     combinations of nodes and networks to keep the system up through intermittent outages. 

     _When dealing with modern distributed systems, Partition Tolerance is not an option. It’s a necessity._
     _Hence, we have to trade between Consistency and Availability._

     **High Consistency**
      
    This States that all nodes/hosts see the same data at the same time from data store. Simply put, performing 
      a read operation will return the value of the most recent write operation causing all nodes to return the 
      same data. A system has consistency if a transaction starts with the system in a consistent state, and ends 
      with the system in a consistent state. In this model, a system can (and does) shift into an inconsistent 
      state during a transaction, but the entire transaction gets rolled back if there is an error during any 
      stage in the process.
      There are different types of consistency like weak/strong/eventual ..more details  in https://github.com/gopalkrushnapattanaik/Interview/wiki/Eventually-Consistent

     **High Availability**

     This condition states that every request gets a response on success/failure. Achieving availability in a distributed system requires that the system remains operational 100% of the time. Every client gets a response, regardless of the state of any individual node in the system. This metric is trivial to measure: either you can submit read/write commands, or you cannot. Hence, the databases are time independent as the nodes need to be available online at all times.


![](https://cdn-images-1.medium.com/max/1600/1*WPnv_6sG9k4oG3S1A09MDA.jpeg)

******************
Partition tolerance means that the cluster continues to function even if there is a "partition" (communication break) between two nodes (both nodes are up, but can't communicate).

In order to get both availability and partition tolerance, you have to give up consistency. Consider if you have two nodes, X and Y, in a master-master setup. Now, there is a break between network communication between X and Y, so they can't sync updates. At this point you can either:


1. Allow the nodes to get out of sync (giving up consistency), or

2. Consider the cluster to be "down" (giving up availability)


All the combinations available are:

* **CA** - data is consistent between all nodes - as long as all nodes are online - and you can read/write from any node and be sure that the data is the same, but if you ever develop a partition between nodes, the data will be out of sync (and won't re-sync once the partition is resolved).
* **CP** - data is consistent between all nodes, and maintains partition tolerance (preventing data desync) by becoming unavailable when a node goes down.
* **AP** - nodes remain online even if they can't communicate with each other and will resync data once the partition is resolved, but you aren't guaranteed that all nodes will have the same data (either during or after the partition)

Practically there cannot be any System which have CA....
