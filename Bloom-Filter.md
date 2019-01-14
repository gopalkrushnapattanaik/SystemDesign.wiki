
# Bloom Filter

Suppose we are trying to check if certain value is present in a given list of elements or not... 

So how can we achieve it.....

* By Linear Search..... Time Complexity - O(N) & Space Complexity - O(N) ---- Bad Idea
* By Binary Search ... Ok but not robust .. still uses Time Complexity - O(logN) & Space Complexity - O(N)
* Use HashTable ... Keep items in HashTable and check ..... Time Complexity O(1) which is pretty good, but still Space Complexity is O(N) as the table grows will be more difficult to maintain and Also In case of Hash Collision we will have to do Linear Probing so the time complexity will still increase....


So to tackle this kind of membership search Bloom Filter is a very efficient probabilistic  data structure which can be used...

_**A Bloom filter is a data structure designed to tell you, rapidly and memory-efficiently, whether an element is present in a set.**_

The price paid for this efficiency is that a Bloom filter is a probabilistic data structure: _**it tells us that the element either definitely is not in the set or may be in the set.**_

_For example, checking availability of username is set membership problem, where the set is the list of all registered username.The price we pay for efficiency is that it is probabilistic in nature that means, there might be some False Positive results. False positive means, it might tell that given username is already taken but actually it’s not._

## Algorithm to calculate Bloom filter ....

* Bloom Filter uses a Bit array 
* The positions of the array will be converted from 0 (default value) to 1 if the hash function result in that position.

* Multiple hash functions will be used to calculate hashes of the input element and the same will be updated in the bit array.

* To decide whether a input is present or nit , again all hash functions calculate the out put and check in the bit array if all positions are having 1 , then that item present /might  present in set, if any one of the position have 0 entry then the item definitely not present in set. 

**According to Theory if one uses 23 Hash Functions to calculate the bits , then the probability of mistake is 1 in 10 million entries** 

more details 
https://www.geeksforgeeks.org/bloom-filters-introduction-and-python-implementation/



## Applications of Bloom filters

* Medium uses bloom filters for recommending post to users by filtering post which have been seen by user.
* Quora implemented a shared bloom filter in the feed backend to filter out stories that people have seen before.
* The Google Chrome web browser used to use a Bloom filter to identify malicious URLs
* Google BigTable, Apache HBase and Apache Cassandra, and Postgresql use Bloom filters to reduce the disk lookups for non-existent rows or columns