# Domain

The domain model makes a project unique. It describes entities, their
relationships, and the logic that operates on them. Build the model around
the requirements and terminology of the problem you need to solve.  To focus
on the complex parts of the problem, keep the domain model separate from
infrastructure concerns such as saving data to a database or building an
HTTP response.

> [!NOTE]
> This separation suits complex systems. If your application mainly creates, reads, updates, and deletes records
> with little business logic, a complex solution adds little value. You can still apply the following domain
> design concepts individually.

## Bounded context

It's nearly impossible to build a model that solves multiple problems that
aren't too complicated by itself. Therefore, it's a good practice to divide
the domain into several use-cases and have a separate model for each
use-case.  We call these separate models "bounded contexts."

## Building blocks

There are various building blocks that are typically used when describing
domain models. It isn't mandatory to use them all.

### Entity

Entity is a uniquely identifiable object such as user, product, payment,
etc. When comparing them, you're checking ID, not the attribute values. If
there are two objects with different attributes but the same ID, they're
considered being the same thing.

### Value object

A value object describes something by its characteristics. For example, a
price consists of a value and a currency.  To compare two value objects,
compare their values. If the values match, the objects are equal.

### Aggregate

An aggregate groups domain objects, such as entities and value objects, with
additional data into a single unit.  It usually represents a compound object
in the domain model, such as a shop order or an employee's HR file.

One component, the root, identifies the aggregate as a whole. Use the root
to access the aggregate.

### Domain event

An aggregate may raise events during processing. For example, when you
confirm an order, the order aggregate can raise an `OrderConfirmed` event so
that other parts of the system can react.

### Data transfer object

Data transfer object or DTO is an object whose only purpose is to hold data
as it is. It's commonly used to pass data between different services.

### Service

Service is a class that contains a standalone operation within the context
of your domain model. See [service components](service.md).

### Repositorio

A repository hides how the application retrieves domain objects. It usually
has two parts, an interface in the domain layer and an implementation in the
infrastructure layer. This lets the domain layer focus on complex business
logic without managing how the application retrieves and saves data.

You usually implement a repository as a service.

### Instantiating building blocks

Entities, value objects, aggregates, and domain events aren't services.
Create them with `new`. Avoid using the DI container to instantiate them.

## Referencias

- [BoundedContext by Martin
  Fowler](https://martinfowler.com/bliki/BoundedContext.html)
- [ValueObject by Martin
  Fowler](https://martinfowler.com/bliki/ValueObject.html)
- [Aggregate by Marting
  Fowler](https://martinfowler.com/bliki/DDD_Aggregate.html)

