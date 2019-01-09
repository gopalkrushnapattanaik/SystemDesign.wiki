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

 * > 
     
     [**CAP-Theorem**](https://github.com/gopalkrushnapattanaik/Interview/wiki/CAP-Theorem)

* > 

   [**ACID vs BASE**](https://github.com/gopalkrushnapattanaik/Interview/wiki/ACID-vs-BASE)

* > 

   [**Partitioning & Sharding Data**](https://github.com/gopalkrushnapattanaik/Interview/wiki/Partitioning-&-Sharding)
   
* > 

   [**Consistent Hashing**](https://github.com/gopalkrushnapattanaik/Interview/wiki/Consistent-Hashing) 

* > **Optimistic vs Pessimistic Locking**

   **Optimistic Locking** is a strategy where you read a record, take note of a version number (other methods to do this involve dates, timestamps or checksums/hashes) and check that the version hasn't changed before you write the record back. When you write the record back you filter the update on the version to make sure it's atomic. (i.e. hasn't been updated between when you check the version and write the record to the disk) and update the version in one hit.

    If the record is dirty (i.e. different version to yours) you abort the transaction and the user can re-start it.

   This strategy is most applicable to high-volume systems and three-tier architectures where you do not necessarily maintain a connection to the database for your session. In this situation the client cannot actually maintain database locks as the connections are taken from a pool and you may not be using the same connection from one access to the next.

   **Pessimistic Locking** is when you lock the record for your exclusive use until you have finished with it. It has much better integrity than optimistic locking but requires you to be careful with your application design to avoid Deadlocks. To use pessimistic locking you need either a direct connection to the database (as would typically be the case in a two tier client server application) or an externally available transaction ID that can be used independently of the connection.

    In the latter case you open the transaction with the TxID and then reconnect using that ID. The DBMS maintains the locks and allows you to pick the session back up through the TxID. This is how distributed transactions using two-phase commit protocols (such as XA or COM+ Transactions) work.

   *Microsoft SQL server defaults to page locking - basically the row you're reading and a few either side. Row locking is more accurate but much slower. It's often worth setting your transactions to read-committed or no-lock to avoid deadlocks while reading.*


* > 

[**Strong vs Eventual Consistency**](https://github.com/gopalkrushnapattanaik/Interview/wiki/Eventually-Consistent)

* > **Relational vs Nosql**

* > **Types Of No Sql**

* > **Caching**

* > **Data Center /Racks/Hosts**

* > **CPU/Memory/hardware/Network bandwidth**

* > **Random vs Sequential Read/write in to hard disk**

* > **HTTP vs HTTP2 vs WebSocket**

* > **TCP/IP Model**

* > **IPV4 vs IPV6**

* > **TCP Vs UDP**

* > **DNS Lookup**

* > **HTTPS & TLS**

* > **Public Key Infrastructure and Certificate Authority**

* > **Symmetric & Asymmetric Key**

* > **Load Balancer L4 & L7**

* > **CDN & Edge**

* > **Bloom Filter & Count min sketch**

* > **Design Patterns and Object Oriented Design**

* > **Virtual Machines and Containers**

* > **Publisher - Subscriber Over a Queue**

* > **MapReduce**

* > **MultiThreading, Concurrency, Locks, Synchronisation**

* > 

[**MicroServices**](https://github.com/gopalkrushnapattanaik/Interview/wiki/Microservices)

* > **Oauth & jwt**

* > 

[**CRUD vs CQRS**](https://github.com/gopalkrushnapattanaik/Interview/wiki/CRUD-vs-CQRS)


### Few More Topics 

* Cassandra
* Couchbase/Mongodb
* MySql
* Memcached
* Redis
* Zookeeper
* Kafka
* NGINX
* HAProxy
* Solar/Elastic Search
* Any BLOB store lie Amazon S3
* Docker 
* Kubernetes/Mesos
* Hadoop/Spark
* HDFS
