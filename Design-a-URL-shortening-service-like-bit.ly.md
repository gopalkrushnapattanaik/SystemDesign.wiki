# Design a URL shortening service like bit.ly

The design problem is more abstract , now lets understand what features or Use cases this service will have from interviewer 

 > **Use Cases** :-

  1. **Shortening** : means take a long url => return a shorter url
  2. **Redirection** : means take a short url and redirect it to corresponding long url

 Few more Use cases we can ask which interviewer might expect
  
  3. **Custom Url** : Will the service support a custom url for each client
  4. **Analytics** : On how much usage of a url and something like that
  5. **Automatic expiration** : should the service support any kind of expiring the urls after certain time or based on some other logic.
  6. **Manual link Removal** : should the system support to allow removing the any url manually
  7. **UI vs API** : should the system will have any UI or it can just expose services to consume.
  8. **High Availability** of the system.


Lets say the interviewer tells to skip point 4,5,6,7.... so we have frozen scope of system


 1. Shortening
 2. Redirection
 3. CustomUrl
 4. High Availability 


Now as we have the scope finalised lets now come to Constraints part of the problem.

>  **Constraints**
 
 Any System will have bare minimum two types of constraints related to 
 
 1. **Traffic** - The amount of traffic system can under go.
 2. **Data** - Amount of Data we will be dealing with

Time to do little bit of Math ...

   Lets ask interviewer now , like 

   how much requests the system will handle in a month ??   **1 BN**

   how many new urls has to be created in a month?? **100 MLN**

  can directly ask data per sec  instead of month but its easier to calculate with data of a month...

`considering the average time span of a URL (1-2 weeks, let's take the average ~ 10 days). Then assumed 1 click per day, keeping in mind that the top 20% got much more traffic than the rest 80%. This makes 100 mln * 10 days * 1 click per day = 1 bln.`

**So Looking at data we can say that 90% traffic would come from redirection & 10 % traffic from Shortening**

So Lets calculate how much traffic would be there per second

We have  request rate = 1 BN/month  = 1,000,000,000/(30 * 24 * 3600) ~ 400 Requests/ Second

 According to our previous calculation  == Roughly 40 Requests/Second  for Shortening (10 % of 400)
 and 360 Requests/Second for Redirection (90% of 400)


Now that we know how much traffic or requests we are going to serve per second lets now come to data part and calculate the amount of data we are going to deal with...

Now We know that we are creating 40 new URLs / second , so lets say we have to maintain 5 years of data so by doing a rough calculation we can come to 40 * 3600 * 24 * 30 * 12 * 5 ==> 6 BN urls.....
 
Lets Assume


  * On an average the long URLs will be having 500 character long i.e. 500 bytes...
  * Lets say we are going to use Base 62 model (a-z,A-Z,0-9) to hash the urls to create short urls, then it is sufficient that we can have 6 bytes hashes for each url which can generate 62^6=56 billion hashes , so our data systems can last roughly 9-10 years which is a good amount of time
  * Now as we will be storing data for both url and short urls together , so lets do a calculation on how much data we are going to store over a period of 5 years ... ==> 5 * 12 * 30 * 24 * 3600 * 40 * 500 ~ 3TB of data for Urls , 5 * 12 *30 * 24 * 3600 * 40 * 6= 36 GB of Hashes....

  * lets calculate how much data we are going to write/ second  ==> 40 * (500+6) =>20K bytes
  * Calcualate how much data we are going to read/Second => 360 * (500+6) =>180K

  

> **Abstract Design**
   
   Now coming to a basic design , it can have one application layer and one data layer.

   1. *Application Service Layer* that serves the requests

         1. ShorteningService

         2. RedirectionService

   2. *Data Storage layer* that keeps the mapping of Hash=>url mapping
   
  We can use the Base 62 Encoding and a 6 byte representation of the long url for shortening

  ```ShortUrl= Base62_Converter(longUrl)(take first 6 bytes of result to form Url)```

For security purpose we can also use some kind of hashing algorithm like md5 along with some salt

  ```ShortUrl= Base62_Converter(md5(longUrl+random_salt))(take first 6 bytes of result to form Url)```

  



> **Understanding Bottlenecks**


  Now that you have your high-level design, start thinking about what bottlenecks it has. Perhaps your system needs a load balancer and many machines behind it to handle the user requests. Or maybe the data is so huge that you need to distribute your database on multiple machines. What are some of the downsides that occur from doing that? Is the database too slow and does it need some in-memory caching?

* In our case even if 400 requests/seconds looks not that much load but the amount data we will be dealing would be 200k bytes /seconds so we need to think of how can we use any caching or sharding of DB to make it faster and should not be a bottle neck. like as 80% requests would be for reading DB so we can think of a caching layer on top of DB which will serve the Redirection service and in this way we will reduce the load on DB .


> **Scaling the abstract design**

  


