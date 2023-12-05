# Structure Explanation

This package proposes a specific structure for each module. This structure is designed to provide predictability for
developers moving between different modules. However, it is also designed so that the module can be _lifted and shifted_
from a modular monolith to a microservice architecture.

This chapter describes that structure, and illustrates why it unlocks moving to a microservice architecture.

# Modular Monolith

When writing a module in a modular monolith, the following top-level structure is used for the folders and namespaces
of classes:

```
- Modules
  - <ModuleName>
    - BoundedContext
    - Client
    - Shared
  - <ModuleName>
    - BoundedContext
    - Client
    - Shared
  - <etc>
```

> Note that there is no framework layer here. The framework would be _outside_ the `Modules` namespace. This is because
the framework is the outermost layer of the architecture, which would consume the module's application bus to dispatch
commands or queries. Examples of how the module is _wired into_ the framework are provided in the relevant chapters.

This structure is described in the following sections.

## Bounded Context

By following a domain-centric approach, the domain is split into logical bounded contexts, that are entirely
encapsulated and loosely coupled from other contexts. This means there is a 1-to-1 relationship between a module and a
bounded context.

The following is an example structure of the bounded context namespace/folders:

```
- BoundedContext
    - Application
        - Commands
            - ...
        - Queries
            - ...
        - IntegrationEvents (inbound)
            - ...
    - Domain
        - Enums
        - Entities
        - Events
        - ValueObjects
        - ...
    - Infrastructure
        - DependencyInjection
        - DomainEvents
        - EventBus
        - Persistence
        - Queue
        - ...
    - ReadModels
        - ...
```

This an indicative structure, which is explained in more detail in the chapters covering the tooling for each layer.

> The bounded context _may_ rely on values from the `Shared` module namespace, but must never use anything from the
`Client` module namespace.

## Client (Optional)

The client namespace is optional, and is only required if the module is consumed directly by other modules. Typically
you should loosely couple modules by using _Integration Events_. However, there are scenarios where one module would
need to call another module directly.

> In a microservice architecture, this would be the point where one microservice representing a bounded context calls
another microservice representing a separate bounded context, e.g. via an API.

The client must not contain any business logic - therefore it must not depend on anything from the bounded context.

## Shared (Optional)

The shared namespace is optional, and is only required if the module has both a bounded context and a client. The shared
namespace is used to share common values between the bounded context and the client. For example, enums and value
objects can be shared across both as it does not make sense to define them in each separately. Read models may also be
shared - because an application query may return them in the bounded context, while an API in the client namespace
may also return them.

Integration events are another example of something that should sit in the shared namespace. That is because the
bounded context should publish them, while clients of the module should subscribe to them. Therefore, the integration
event should be defined in the shared namespace, so both can reference them.

Therefore, an example structure for the shared namespace is:

```
Shared
    - Enums
    - IntegrationEvents
    - ReadModels
    - ValueObjects
```

# Microservice Architecture

The module structure described above is designed to be _lifted and shifted_ to a microservice architecture. This is
achieved as follows. Or if the module is starting life as a microservice, this is the structure that should be used from
the start.

## Shared

If the module has a shared namespace, it must be moved to a Composer package. This means it can be required by both
the bounded context and the client code.

## Bounded Context

The bounded context namespace would be _lifted and shifted_ to the microservice codebase. This is because the
microservice is the architectural representation of the bounded context. This means the microservice can execute
the module's encapsulated business logic via the application bus - dispatching either commands or queries.

If there is a shared namespace, it can be installed into the microservice via Composer.

## Client

The client namespace would be moved to a Composer package. This means any other module (including those split to other
microservices) can require it as needed. This is because the client namespace is the architectural representation of
the coupling between modules - either expressed through integration events or direct calls via an API.

The client Composer package can require the shared Composer package.