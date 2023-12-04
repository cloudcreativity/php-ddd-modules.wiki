# cloudcreativity/ddd-modules

**Write highly encapsulated and loosely coupled modules, for domain-centric architecture.**

## Why?

A common problem that we need to solve as architects and software engineers is how to move away from a monolithic
architecture, to _"something better"_.

For some time, micro-services have been seen as the answer. However, stating that the desired architecture is
micro-services is easy; the difficulties it poses are:

1. how to get from a monolithic architecture to a micro-services architecture incrementally - because a full re-write
   is rarely an option; and
2. it introduces significant infrastructure complexity which may not be appropriate for all software systems - so you
   may want to avoid this complexity now, but build in a way that provides an easy transition to micro-services in the
   future.

This can be solved by using a _modular monolith_ architecture to transition from the monolith to micro-services in an
incremental way.

This package provides a toolset for writing highly encapsulated and loosely coupled modules. These modules can start
their life within a monolith, helping modularise it while providing a clear pathway to _lifting and shifting_ the module
to an independent micro-service. Or alternatively, some modules can start their life immediately as a micro-service
while using this package to ensure they are implemented in a consistent way to all other modules.

## How to Use this Package?

This package provides a common PHP toolset for writing these modules.

**It can be tempting to dive straight into the code - you'll need to resist that temptation!**

The key to achieving highly encapsulated and loosely coupled modules is _how you use the tools in this package_. That is
described in the documentation - so ensure you read the docs before using these tools.

## Inspiration

The tools provided by this package have emerged out of a real-life project -
[dancecloud.com](https://www.dancecloud.com).

DanceCloud followed a fairly typical journey of development - evolving from a prototype of an idea, to an application
with a high level of complexity, and lots of interdependent and highly-coupled features. Like many projects, it had
become a complex monolith.

Looking at a long list of additional features to add, a better architecture and a domain-centric approach was
desperately needed. Although micro-services would in theory be desirable, they would add complexity to the
infrastructure which would be unnecessary for the size of the project.

The solution was to incrementally transition to a modular monolith - but doing this in a way which would provide a clear
path to micro-services in the future. I.e. an evolution along these lines:

1. Monolith
2. Monolith + some modules
3. Modular Monolith
4. Modular Monolith + some modules extracted to micro-services
5. Micro-service architecture

This package - and in particular, the documentation describing how to use it - is the solution to this problem.
