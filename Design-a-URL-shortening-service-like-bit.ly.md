# Design a URL shortening service like bit.ly

The design problem is more abstract , now lets understand what features or Use cases this service will have from interviewer 

 **Use Cases** :-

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

 **Constraints**
 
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

We have  request rate = 1 BN/month  = 1,000,000,000/30*24*3600 ~ 400 Requests/ Second

Now According to our previous calculation  == Roughly 40 Requests/Second  for Shortening (10 % of 400)
 and 360 Requests/Second for Redirection (90% of 400)



  


