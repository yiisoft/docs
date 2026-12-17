# Domínio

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

## Blocos de construção

Existem vários blocos de construção normalmente usados para descrever
modelos de domínio. Não é obrigatório usar todos.

### Entidade

Entidade é um objeto identificável de forma única, como um usuário, um
produto, um pagamento etc. Ao comparar entidades, você verifica o ID, não os
valores dos atributos. Se dois objetos têm atributos diferentes, mas o mesmo
ID, eles são considerados a mesma coisa.

### Value object

A value object describes something by its characteristics. For example, a
price consists of a value and a currency.  To compare two value objects,
compare their values. If the values match, the objects are equal.

### Agregado

An aggregate groups domain objects, such as entities and value objects, with
additional data into a single unit.  It usually represents a compound object
in the domain model, such as a shop order or an employee's HR file.

One component, the root, identifies the aggregate as a whole. Use the root
to access the aggregate.

### Evento de domínio

An aggregate may raise events during processing. For example, when you
confirm an order, the order aggregate can raise an `OrderConfirmed` event so
that other parts of the system can react.

### Data transfer object

Data transfer object, ou DTO, é um objeto cujo único propósito é guardar
dados como estão. Ele é comumente usado para passar dados entre diferentes
serviços.

### Serviço

Service is a class that contains a standalone operation within the context
of your domain model. See [service components](service.md).

### Repositório

A repository hides how the application retrieves domain objects. It usually
has two parts, an interface in the domain layer and an implementation in the
infrastructure layer. This lets the domain layer focus on complex business
logic without managing how the application retrieves and saves data.

You usually implement a repository as a service.

### Instanciando os blocos de construção

Entities, value objects, aggregates, and domain events aren't services.
Create them with `new`. Avoid using the DI container to instantiate them.

## Referências

- [BoundedContext, por Martin
  Fowler](https://martinfowler.com/bliki/BoundedContext.html)
- [ValueObject, por Martin
  Fowler](https://martinfowler.com/bliki/ValueObject.html)
- [Aggregate, por Martin
  Fowler](https://martinfowler.com/bliki/DDD_Aggregate.html)

