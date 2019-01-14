_In computing, the **count–min sketch (CM sketch) is a probabilistic data structure that serves as a frequency table of events in a stream of data**. It uses hash functions to map events to frequencies, but **unlike a hash table uses only sub-linear space**, at the expense of over counting some events due to collisions._


In an ideal case for retrieving frequency of any streaming data we use HashTable as we can Store the HashValues in the Hash table and retrieve them easily at O(1). But by doing so we are storing all the data in the hash tables which will fall in to super liner Memory usage for  very large (infinite) streaming of data.

![](https://i.stack.imgur.com/iKoLO.jpg)


To tackle this memory in efficiency model , we can use count min sketch to calculate the frequency in sub liner space , because in this case we will not be storing the complete values of data stream , instead we will use on
 2 X 2 matrix to compute the frequency, where number of rows would be number of Hash functions we are using and columns would be number of out come of the HashFunctions.

 
![count min sketch algorithm](https://www.waitingforcode.com/public/images/articles/count_min_sketch.png)



Lets understand the count min sketch algorithm with an example








