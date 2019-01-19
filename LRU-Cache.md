## LRU Caching

LRU (Least Recently Used) is Cache eviction policy , that is used normally in all good caching tools.as the name suggests the least recently used item is flushed or evicted from the cache if the cache capacity reached to its limit.

As we know Caching is nothing but a Key ,value . So we to access and get an element in a constant time complexity We can use HashTable Data Structure. 

But we have to know which element is accessed most recently and which on accessed lease recently so that we can evict the same...

LRU Cache can easily be implemented using a data structure that is combination of a HashTable/HashMap and a DoublyLinked - LinkedList .

This will be an efficient data structure as , removing and inserting nodes in a doubly linked lined list takes constant time . So Over all we will have a Caching Mechanism that will operate in Constant time.


