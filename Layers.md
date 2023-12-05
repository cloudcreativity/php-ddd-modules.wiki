# Domain-Centric Layers

This package is designed to be used with a domain-centric approach. This means that the layers are organized by domain,
not by technical concerns. This is a common approach in DDD (Domain-Driven Design) and ensures clean architecture.

The layers, starting from the inner-most domain layer, are:

1. Domain
2. Infrastructure
3. Application
4. Framework (e.g. encompassing presentation and delivery)

## Domain Layer

The domain layer contains the domain entities, aggregate roots and business logic. It is the core of the module and
should be entirely encapsulated - i.e. it must not depend on any other layer. This allows you to structure your domain
entities and aggregate roots in a way that ensures they cleanly encapsulate business logic, ensuring the logic is easy
to reason about and test.

> It is common in monoliths for entities (or _models_) to be entwined with the database layer, or entirely coupled via
the use of an ORM or Active Record implementation. This is a database-centric approach, and must be avoided in a
domain-centric approach. The domain layer should be entirely independent of the database structure. The mapping of
these entities to and from a database structure is entirely separate and a concern of your persistence implementation
in the infrastructure layer. Internally within the infrastructure layer, you can use an ORM or Active Record pattern
if you wish, but this should not be exposed outside of the persistence implementation.

## Infrastructure Layer

This layer accesses any external services or resources required for the implementation. Examples include:

1. Persistence, e.g. database, file system, caching mechanism, etc.
2. Third-party services, e.g. a payment gateway or email service.
3. External APIs, e.g. a REST API or gRPC service - including microservices within your architecture.

The infrastructure layer can depend on the domain layer, but not vice-versa. For example, your persistence
implementations would need to map a domain entity or aggregate root to and from a database structure.

The infrastructure layer must not depend on any layers _above_ it, i.e. the application and framework layers.

## Application Layer

The application layer contains the use cases of the module. These are the business processes that can be executed and
are the entry point for the module. The application layer composes the execution of business logic via the domain layer
and how these changes are persisted and communicated via the infrastructure layer.

This package uses a Command Query Responsibility Segregation (CQRS) pattern for the application layer. This pattern
separates read (query) and write (command) operations, which makes the module easy to reason about and test:

- **Commands** - operations that modify and mutate the state of the system.
- **Queries** - operations that read the current state of the system (and are guaranteed never to modify the state).

Additionally, the application layer contains **integration event subscribers**. These define how the bounded context
responds to events published from other modules in the system, ensuring loose coupling between the modules.

## Framework Layer

The framework layer is the outer-most layer and encompasses the presentation and delivery of the module. We've
chosen to call this the _framework layer_ rather than the _presentation layer_ because with modern PHP frameworks,
such as Laravel, commands and queries can be executed and presented via a range of delivery mechanisms, including:

- HTTP requests and responses (encompassing HTML, JSON, etc.)
- Console commands
- Queued jobs
- Scheduled jobs
- Etc.

This package is framework agnostic, so you can use it with any framework or any legacy application that does not use a
framework. However, throughout the documentation we will use Laravel as an example framework.

The framework layer will typically:

1. Dispatch commands via the application bus.
2. Execute queries via the application bus.
3. Implement infrastructure components (expressed as interfaces in the infrastructure layer) where framework tooling is
   to be used. E.g. a Laravel implementation of a persistence interface that internally uses Eloquent models.
