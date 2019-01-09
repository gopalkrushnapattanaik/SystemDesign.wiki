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

 * > **Vertical vs Horizontal scaling**
                                     
     Vertical Scaling is a type of scaling where we add more resources such as CPU/Hard drive/Memory in a host to 
     increase its capacity. This type of scaling has its own limitation as we cannot scale to a very high value as 
     the system will have a max limit.       

     Horizontal scaling is a type of scaling where we add more and more hosts which can serve requests in parallel 
     in a distributed manner . This scaling is more efficient and distributed compared to vertical scaling.
     
     for more visit https://www.esds.co.in/blog/vertical-scaling-horizontal-scaling/#sthash.kjOZcTXI.dpbs 

 * > **CAP Theorem**
      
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


* > **ACID vs BASE**


   When it comes to NoSQL databases, data consistency models can sometimes be strikingly different than those used 
   by relational databases (as well as quite different from other NoSQL stores).The two most common consistency 
   models are known by the acronyms ACID and BASE, both consistency models come with advantages and disadvantages 
   and neither is always a perfect fit.

   **The ACID Consistency Model**

   The traditional relational data base model  comes with ACID properties, The key ACID guarantee is that it 
   provides a safe environment in which to operate on your data. 

   The ACID acronym stands for:
   
   **Atomic** : All operations in a transaction succeed or every operation is rolled back.

   **Consistent** : On the completion of a transaction, the database is structurally sound.

   **Isolated** : Transactions do not contend with one another. Contentious access to data is moderated by the database so that transactions appear to run sequentially.
 
   **Durable** : The results of applying a transaction are permanent, even in the presence of failures.

   ACID properties mean that once a transaction is complete, its data is consistent (tech lingo: write consistency) and stable on disk, which may involve multiple distinct memory locations.

  Write consistency is a wonderful thing for application developers, but it also requires sophisticated locking which is typically a heavyweight pattern for most use cases.

   **The BASE Consistency Model**
  
   For many domains and use cases, ACID transactions are far more pessimistic (i.e., they’re more worried about data safety) than the domain actually requires.

   In the NoSQL database world, ACID transactions are less fashionable as some databases have loosened the requirements for immediate consistency, data freshness and accuracy in order to gain other benefits, like scale and resilience.

  Here’s how the BASE acronym breaks down:

  **Basic Availability** : The database appears to work most of the time.

  **Soft-state** : Stores don’t have to be write-consistent, nor do different replicas have to be mutually consistent all the time.

  **Eventual consistency** : Stores exhibit consistency at some later point (e.g., lazily at read time).
BASE properties are much looser than ACID guarantees, but there isn’t a direct one-for-one mapping between the two consistency models (a point that probably can’t be overstated).


* > **Partitioning & Sharding Data**

    Sharding (also known as Data Partitioning) is the process of splitting a large dataset into many small partitions which are placed on different machines. Each partition is known as a "shard".
    
    Each shard has the same database schema as the original database. Most data is distributed such that each row appears in exactly one shard. The combined data from all shards is the same as the data from the original database.

   **Some common Sharding or Data Partitioning Schemes**
   
     **Horizontal or Range Based Sharding** :  

     In this case, the data is split based on the value ranges that are inherent in each entity. For example, the if you store the contact info for your online customers, you might choose to store the info for customers whose last name starts with A-H on one shard, while storing the rest on another shard.

    The disadvantage of this scheme is that the last names of the customers may not be evenly distributed. You might have a lot more customers whose names fall in the range of A-H than customers whose last name falls in the range I-Z. In that case, your first shard will be experiencing a much heavier load than the second shard and can become a system bottleneck.

    Nevertheless, the benefit of this approach is that it's the simplest sharding scheme available. Each shard also has the same schema as the original database. Your application layer is relatively simple because in most scenarios, you'll not need to combine data from multiple shards to answer any query.

   It works well for relative non static data -- for example to store the contact info for students in a college because the data is unlikely to see huge churn.

     **Vertical Sharding** : 

     In this case, different features of an entity will be placed in different shards on different machines. For example, in a LinkedIn like application, an user might have a profile, a list of connection and a set of articles he has authored. In Vertical sharding scheme , we might place the various user profiles on one shard, the connections on a second shard and the articles on a third shard.

    The main benefit of this scheme is that you can handle the critical part of your data (for examples User Profiles) differently from the not so critical part of your data (for example, blog posts) and build different replication and consistency models around it.

   The two main disadvantages of vertical sharding scheme are as follows:

   1. Depending on your system, your application layer might need to combine data from multiple shards to answer a query. For example, a profile view request will need to combine data from the User Profile, Connections and Articles shard. This increases the development and operational complexity of the system.

   2. If your Site/system experiences additional growth then it may be necessary to further shard a feature specific database across multiple servers.

     **Key or hash based sharding** : 
     
     In this case, an entity has a value ( Eg. IP address of a client application) which can be used as an input to a hash function and a resultant hash value generated. This hash value determines which database server(shard) to use.

    As a simple example, imagine you have 4 database servers and each request contained an application id which was incremented by 1 every time a new application is registered.

    In this case, you can simply perform a modulo operation on the application id with the number 4 and take the remainder to determine which server the application data should be placed on.
   
    The main drawback of this method is that elastic load balancing ( dynamically adding/removing database servers) becomes very difficult and expensive. 

    For example, if we wanted to add 6 more servers, majority of the keys would need to be remapped and migrated to new servers. Also, the hash function will need to be changed from modulo 4 to modulo 10.

    While the migration of data is in effect , neither the new nor the old hash function is fully valid. So in effect, a large number of the requests cannot be serviced and you'll incur a downtime till the migration completes.

    This problem is easily solved by Consistent hashing.

     **Directory based sharding** : 

     Directory based shard partitioning involves placing a lookup service in front of the sharded databases. The lookup service knows the current partitioning scheme and keeps a map of each entity and which database shard it is stored on. The lookup service is usually implemented as a webservice.

     The client application first queries the lookup service to figure out the shard (database partition) on which the entity resides/should be placed. Then it queries / updates the shard returned by the lookup service.
     
  For more details visit https://www.acodersjourney.com/database-sharding/


        




