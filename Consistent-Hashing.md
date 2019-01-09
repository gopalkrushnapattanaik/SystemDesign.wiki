* > **Consistent Hashing**
  
    Before dive deeper in to this concept lets first understand what is hashing and how it is used. 


   **Hashing**

   Often while coding we needed to store a key and value type data and that has to be retrieved very fast . So this can be done traditionally using HashTables.

   Hashing deals with these 
     1. Key
     2. Value
     3. Hash Function [H(x)]
     4. Hash Table with key and a bucket for holding values 


   How the Table key location is determined
   
                    H(Key) % TableSize = Table Index


 ![](https://www.cs.cmu.edu/~adamchik/15-121/lectures/Hashing/pix/hashing1.bmp)
  


   



 In this way We can get the value for a key in  O(1) time complexity. 

    
   But there are cases when for different keys can have same Table Index , in that case the value will be overridden and hence will result wrong value for a given key, to tackle with this problem of **Hash Collision** ,we have to store the values along with its keys as a linked list in the same table index, so that we can check the equals on Key whenever a hash collision occurs while getting value. 

   In case of collision the worst case we can get the value for a key in O(n) time complexity , if we use more robust data structure like BST instead of linked list then the retrieval can still be faster with time complexity of O(logN) .

   Till now its clear but lets say we are adding more table locations or removing some table location to increase the efficiency if this structure , for example lets say we have large number of collisions and hence the over all performance is degrading so we will be increasing the table size from the initial size, in this case what would happen is we will end up with re-hashing all the existing available keys as well according to new formula as  module operator has been now changed because of a change in table size.

  So complete rehashing and re arranging table structure altogether need to happen and this is a very costly operation and time consuming and hence to deal with such scenarios we have a new concept called **Consistent Hashing** .



  ***Consistent Hashing***

  Now Lets Imagine instead of using the Modulo operator we consider the Table indexes to store values of those keys whose hash function value comes under a certain range.

for e.g.
   
![](https://github.com/gopalkrushnapattanaik/Interview/blob/master/Screen%20Shot%202019-01-09%20at%206.13.51%20PM.png)
 

By looking at the table above we can easily find out that how the hash ranges repeats to the tables indexes , this 
can be represented easily by a Circle or Ring, called **Hash Ring** , the main advantage of this type of hashing is its elasticity nature and it successfully avoids the need of rehashing the entire table in case of a table index added or removed.

Here is the Hash Ring representation of the table above.

![](https://github.com/gopalkrushnapattanaik/Interview/blob/master/HashRing.png)


  
Now Lets say we are trying to remove the index 4 , the new HashRing will be looking like this

![](https://github.com/gopalkrushnapattanaik/Interview/blob/master/hashRing4.png)


Lets say we are adding one index instead of removing then the new Ring will be like this

![](https://github.com/gopalkrushnapattanaik/Interview/blob/master/HashRing-5Index.jpg)

**By looking at the ConsistentHashRings we can say that now whenever we add or remove new indexes we are not making changes to all the indexes , when we removed the index-4, all the hash keys now falls in to index-0 all other indexes remain un-touched, similarly when we added index-5,  only index-0 went changes where the keys under the range of 5000-5999 migrated to the new index.**


**Applications of Consistent Hashing**

* Elastically scaling in or scaling out using Load balancers. where we can effortlessly add new servers to service or remove existing servers .

* Caching of Data in key value pairs like memcached.

* Database Sharding using consistent hashing to add or remove shards to existing partitions. (Amazon Dynamo / Cassandra...)
  