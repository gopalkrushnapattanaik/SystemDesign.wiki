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
