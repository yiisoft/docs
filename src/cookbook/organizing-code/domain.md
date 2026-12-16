# Domain

The domain model makes a project unique. It describes entities, their relationships, and the logic that operates
on them. Build the model around the requirements and terminology of the problem you need to solve.
To focus on the complex parts of the problem, keep the domain model separate from infrastructure concerns
such as saving data to a database or building an HTTP response.

> [!NOTE]
> This separation suits complex systems. If your application mainly creates, reads, updates, and deletes records
> with little business logic, a complex solution adds little value. You can still apply the following domain
> design concepts individually.

## Bounded context

It's nearly impossible to build a model that solves multiple problems that aren't too complicated by itself. Therefore,
it's a good practice to divide the domain into several use-cases and have a separate model for each use-case.
Such separated models are called "bounded contexts."

## Building blocks

There are various building blocks that are typically used when describing domain models. It isn't mandatory to use
them all.

### Entity

Entity is a uniquely identifiable object such as user, product, payment, etc. When comparing them, you're checking ID,
not the attribute values. If there are two objects with different attributes but the same ID, they're considered
being the same thing.

### Value object

Value object describes an object by its characteristics. For example, a price that consists of value and currency. When
comparing such objects, you're checking actual values. If they match, an object is considered to be the same.

### Aggregate

Aggregate is a set of domain objects such as entities and value objects and additional data that could be treated as
a single unit. It usually represents a compound object from a domain model such as shop order or HR person dossier.

One component, the root, identifies the aggregate as a whole. Use the root to access the aggregate.

### Domain event

An aggregate, while processed, may raise events. For example, when order is confirmed, `OrderConfirmed` event would
be risen so other parts of the system may react on these.

### Data transfer object

Data transfer object or DTO is an object whose only purpose is to hold data as it is. It's commonly used to pass data
between different services.

### Service

Service is a class that contains a standalone operation within the context of your domain model. See [service
components](service.md).

### Repository

The repository task is to abstract away how domain objects are obtained. These are usually separated into two parts: an interface
that stays in the domain layer and an implementation that's situated in the infrastructure layer. In such a way, domain doesn't
care how data is obtained and saved and may be focused around the complicated business logic instead.

Repository is usually implemented as a service.

### Instantiating building blocks

Entity, value object, aggregate, and domain events aren't services and shouldn't be instantiated through DI container.
Using `new` is the way to go with these.

## References

- [BoundedContext by Martin Fowler](https://martinfowler.com/bliki/BoundedContext.html)
- [ValueObject by Martin Fowler](https://martinfowler.com/bliki/ValueObject.html)
- [Aggregate by Marting Fowler](https://martinfowler.com/bliki/DDD_Aggregate.html)

