NoSQL database, also called Not Only SQL, is an approach to data management and database design that’s useful for very large sets of distributed data. NoSQL, which encompasses a wide range of technologies and architectures, seeks to solve the scalability and big data performance issues that relational databases weren’t designed to address. NoSQL is especially useful when an enterprise needs to access and analyse massive amounts of unstructured data or data that’s stored remotely on multiple virtual servers in the cloud.


  **Benefits of NoSQL databases**  


   NoSQL databases provide various important advantages over traditional relational databases. A few core features of NoSQL are listed here, which apply to most NoSQL databases.

  1. **Schema agnostic:**  

     NoSQL databases are schema agnostic. You aren’t required to do a lot on designing your schema before you can store data in NoSQL databases. You can start coding, and store and retrieve data without knowing how the database stores and works internally. If you need advanced functionality, then you can customise the schema manually before indexing the data. Schema agnosticism may be the most significant difference between NoSQL and relational databases.

  2. **Scalability:**
 
      NoSQL databases support horizontal scaling methodology that makes it easy to add or reduce capacity quickly without tinkering with commodity hardware. This eliminates the tremendous cost and complexity of manual sharding that is necessary when attempting to scale RDBMS.

  3. **Performance:** 


     Some databases are designed to operate best (or only) with specialised storage and processing hardware. With a NoSQL database, you can increase performance by simply adding cheaper servers, called commodity servers. This helps organisations to continue to deliver reliably fast user experiences with a predictable return on investment for adding resources again, without the overhead associated with manual sharding.

  4. **High availability:** 

     NoSQL databases are generally designed to ensure high availability and avoid the complexity that comes with a typical RDBMS architecture, which relies on primary and secondary nodes. Some ‘distributed’ NoSQL databases use a masterless architecture that automatically distributes data equally among multiple resources so that the application remains available for both read and write operations, even when one node fails.

  5. **Global availability:** 

     By automatically replicating data across multiple servers, data centres or cloud resources, distributed NoSQL databases can minimise latency and ensure a consistent application experience wherever users are located. An added benefit is a significantly reduced database management burden of manual RDBMS configuration, freeing operations teams to focus on other business priorities.



## Types of NoSQL databases

 1. **Key-Value Based** 
     * From an API perspective, key-value stores are the simplest NoSQL data stores to use.
     * The client can either get the value for the key, assign a value for a key or delete a key from the data store. The value is a blob that the data store just stores, without caring or knowing what’s inside; it’s the responsibility of the application to understand what was stored. Since key-value stores always use primary-key access
    * They generally have great performance and can be easily scaled. The key-value database uses a hash table to store unique keys and pointers (in some databases it’s also called the inverted index) with respect to each data value it stores. There are no column type relations in the database; hence, its implementation is easy.
    * Key-value databases give great performance and can be very easily scaled as per business needs.
    
    * Use cases: Here are some popular use cases of the key-value databases:

           * For Caching key value for faster access
           * For storing user session data
           * Maintaining schema-less user profiles
           * Storing user preferences
           * Storing shopping cart data


    * Few Examples are Riak, Amazon Dynamo, Redis,Memcached

 2. **Document Based**
    * Document store NoSQL databases are similar to key-value databases in that there’s a key and a value. Data is stored as a value. Its associated key is the unique identifier for that value. The difference is that, in a document database, the value contains structured or semi-structured data. This structured/semi-structured value is referred to as a document and can be in XML, JSON or BSON format.
  
    * Document store NoSQL databases are not the right choice if you have to run complex search queries or if your application requires complex multiple operation transactions.


    * Use cases: Document based NoSQL databases are usually used in:

          * E-commerce platforms
          * Content management systems
          * Analytics platforms
          * Blogging platforms

    * Examples of document store NoSQL databases are MongoDB, Apache CouchDB and Elasticsearch.
   
 3. **Wide-Column Based**

      * In column-oriented NoSQL databases, data is stored in cells grouped in columns of data rather than as rows of data. Columns are logically grouped into column families. Column families can contain a virtually unlimited number of columns that can be created at runtime or while defining the schema.

      * Read and write is done using columns rather than rows. Column families are groups of similar data that is usually accessed together. As an example, we often access customers’ names and profile information at the same time, but not the information on their orders.

     * The main advantages of storing data in columns over relational DBMS are fast search/access and data aggregation. Relational databases store a single row as a continuous disk entry. Different rows are stored in different places on the disk while columnar databases store all the cells corresponding to a column as a continuous disk entry, thus making the search/access faster.

     * Use cases: column based NoSQL databases are usually used in:

            * Content management systems
            * Blogging platforms
            * Systems that maintain counters
            * Services that have expiring usage
            * Systems that require heavy write requests (like log aggregators)
     
    * Examples of column store NoSQL databases are Cassandra and Apache Hadoop Hbase.


 4. **Graph-Based**
  
     * Graph databases are basically built upon the Entity – Attribute – Value model.

     * Entities are also known as nodes, which have properties. It is a very flexible way to describe how data relates to other data.

     * Nodes store data about each entity in the database, relationships describe a relationship between nodes, and a property is simply the node on the opposite end of the relationship. Whereas a traditional database stores a description of each possible relationship in foreign key fields or junction tables, graph databases allow for virtually any relationship to be defined on-the-fly.

     * Use cases: Graph base NoSQL databases are usually used in:

             * Fraud detection 

             * Graph based search

             * Network and IT operations

             * Social networks, etc
     

    * Examples of graph base NoSQL databases are Neo4j, ArangoDB and OrientDB.


References :-  https://opensourceforu.com/2017/05/different-types-nosql-databases/

