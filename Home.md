Welcome to the Interview wiki!
# Tech Interview
This Repository is a Technology knowledge base targated for preparing technical interviews

``` This section contains the pre-reads and concepts which we must know before we go through system design section . This section gives a basic idea on each of these topics and provides links to know more about those concepts if you want to go in depth. ```

## System Design Introduction

Here are give below few pointes, Which will help in designing the system ..

* Features
* Define APIs
* Availability
* Latency/Performance
* Scalability
* Durability
* Class
* Security & Privacy
* Cost effectiveness

## The Must Read Concepts 

* **Vertical vs Horizontal scaling**
                                     
    `Vertical Scaling is a type of scaling where we add more resources such as CPU/Hard drive/Memory in a host to 
     increase its capacity. This type of scaling has its own limitation as we cannot scale to a very high value as 
     the system will have a max limit.`        
    `Horizontal scaling is a type of scaling where we add more and more hosts which can serve requests in parallel 
     in a distributed manner . This scaling is more efficient and distributed compared to vertical scaling.`
     
     for more visit https://www.esds.co.in/blog/vertical-scaling-horizontal-scaling/#sthash.kjOZcTXI.dpbs 

* **CAP Theorem**
      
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

     **High Availability**

     This condition states that every request gets a response on success/failure. Achieving availability in a distributed system requires that the system remains operational 100% of the time. Every client gets a response, regardless of the state of any individual node in the system. This metric is trivial to measure: either you can submit read/write commands, or you cannot. Hence, the databases are time independent as the nodes need to be available online at all times.


![](https://cdn-images-1.medium.com/max/1600/1*WPnv_6sG9k4oG3S1A09MDA.jpeg)


* **ACID vs BASE**


* **

        




