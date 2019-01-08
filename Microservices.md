
* What are Microservices?

   The microservice architectural style is an approach to developing a single application as a suite of small services, each running in its own process and communicating with lightweight mechanisms, often an HTTP resource API. These services are built around business capabilities and independently deployable by fully automated deployment machinery. There is a bare minimum of centralized management of these services, which may be written in different programming languages and use different data storage technologies.  (James Lewis and Martin Fowler )
   
 * Benifits
 
    1. Strong Module Boundaries: Microservices reinforce modular structure, which is particularly important for larger teams.
       (more details :- https://martinfowler.com/articles/microservice-trade-offs.html#boundaries )
       
    2. Independent Deployment: Simple services are easier to deploy, and since they are autonomous, are less likely to cause    system failures when they go wrong.(more details :- https://martinfowler.com/articles/microservice-trade-offs.html#deployment)

    3. Technology Diversity: With microservices you can mix multiple languages, development frameworks and data-storage technologies.(more details :- https://martinfowler.com/articles/microservice-trade-offs.html#diversity)
    
 * Few Drawbacks
   
    1. Distribution: Distributed systems are harder to program, since remote calls are slow and are always at risk of failure.
       (for more visit :- https://martinfowler.com/articles/microservice-trade-offs.html#distribution)
       
    2. Eventual Consistency: Maintaining strong consistency is extremely difficult for a distributed system, which means everyone has to manage eventual consistency. (https://martinfowler.com/articles/microservice-trade-offs.html#consistency)
    
    3. Operational Complexity: You need a mature operations team to manage lots of services, which are being redeployed regularly.(https://martinfowler.com/articles/microservice-trade-offs.html#ops)
    

### Monoliths Vs Microservices 

 The majority of software systems should be built as a single monolithic application. Do pay attention to good modularity within that monolith, but don't try to separate it into separate services.

The complexity that drives us to microservices can come from many sources
 * Dealing with large teams
 * multi-tenancy, supporting many user interaction models
 * allowing different business functions to evolve independently
 * scaling
 * But the biggest factor is that of sheer size - people finding they have a monolith that's too big to modify and deploy.

Here is below graph that shows analogy of monlith vs microservices productivity (sources:- https://martinfowler.com/bliki/MicroservicePremium.html ) 
![monoliths vs microservices ](https://martinfowler.com/bliki/images/microservice-verdict/productivity.png)

   