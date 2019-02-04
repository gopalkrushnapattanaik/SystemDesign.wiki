## LRU Caching

LRU (Least Recently Used) is Cache eviction policy , that is used normally in all good caching tools.as the name suggests the least recently used item is flushed or evicted from the cache if the cache capacity reached to its limit.

As we know Caching is nothing but a Key ,value . So we to access and get an element in a constant time complexity We can use HashTable Data Structure. 

But we have to know which element is accessed most recently and which on accessed lease recently so that we can evict the same...

LRU Cache can easily be implemented using a data structure that is combination of a HashTable/HashMap and a DoublyLinked - LinkedList .

This will be an efficient data structure as , removing and inserting nodes in a doubly linked lined list takes constant time . So Over all we will have a Caching Mechanism that will operate in Constant time.

### Example

## Lets Design a LRU Cache of capacity 3 

Added 3 key ,values to Cache...


![](https://github.com/gopalkrushnapattanaik/SystemDesign/blob/master/Screen%20Shot%202019-01-20%20at%2012.12.47%20AM.png)

Added 4th Key Value 

![](https://github.com/gopalkrushnapattanaik/SystemDesign/blob/master/Screen%20Shot%202019-01-20%20at%2012.13.47%20AM.png)

Here is how linked list is updated...

![](https://github.com/gopalkrushnapattanaik/SystemDesign/blob/master/LRU.jpg)


Here is the Coding implementation ... 
https://github.com/gopalkrushnapattanaik/practice/blob/master/Algorithms/src/com/practice/algorithm/lrucache/LRUCache.java

Another simple implementation of LRUCache can be achieved effectively in java by using LinkedHashMap, which provides insertion order and can also maintain access order also we can override the remove eldest entry from the map conditionally by checking size.

https://github.com/gopalkrushnapattanaik/practice/blob/master/Algorithms/src/com/practice/algorithm/lrucache/LRUCacheUsingLinkedHashMap.java 
