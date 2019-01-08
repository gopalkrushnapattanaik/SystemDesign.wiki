### CRUD 

``` CRUD stands for Create ,Read, Update and  Delete , In the simplest case, our interactions are all about storing and retrieving these records. ```

``` As our needs become more sophisticated we steadily move away from that model. We may want to look at the information in a different way to the record store, perhaps collapsing multiple records into one, or forming virtual records by combining information for different places. On the update side we may find validation rules that only allow certain combinations of data to be stored, or may even infer data to be stored that's different from that we provide. ```

![CRUD](https://martinfowler.com/bliki/images/cqrs/single-model.png)


### CQRS

``` The change that CQRS introduces is to split that conceptual model into separate models for update and display, which it refers to as Command and Query respectively following the vocabulary of CommandQuerySeparation. The rationale is that for many problems, particularly in more complicated domains, having the same conceptual model for commands and queries leads to a more complex model that does neither well. ```

The fundamental idea is that we should divide an object's methods into two sharply separated categories:

 1. Queries: Return a result and do not change the observable state of the system (are free of side effects).
 2. Commands: Change the state of a system but do not return a value.

![CQRS](https://martinfowler.com/bliki/images/cqrs/cqrs.png)


CQRS naturally fits with some other architectural patterns.

As we move away from a single representation that we interact with via CRUD, we can easily move to a task-based UI.
* CQRS fits well with event-based programming models. It's common to see CQRS system split into separate services communicating with Event Collaboration. This allows these services to easily take advantage of Event Sourcing.
* Having separate models raises questions about how hard to keep those models consistent, which raises the likelihood of using eventual consistency.
* For many domains, much of the logic is needed when you're updating, so it may make sense to use EagerReadDerivation to simplify your query-side models.
* If the write model generates events for all updates, you can structure read models as EventPosters, allowing them to be MemoryImages and thus avoiding a lot of database interactions.
* CQRS is suited to complex domains, the kind that also benefit from Domain-Driven Design.