# Introduction

When implementing a domain-centric module, one of the key patterns to follow is _encapsulation_. This ensures there are
defined entry-points to the module, and none of its internal concerns or implementation semantics are exposed to the
outside world.

This enforces a clean architecture, ensuring that modules are loosely coupled. However, it is also important because it
lowers the cognitive load on developers working with the module. Encapsulation means a module is easy to reason about,
because the developer only needs to think about the module _itself_, not the outside world.

# Coupling

Although modules are encapsulated, there are times when module-to-module communication is required. For example, an
in-person "event management" bounded context may need to amend its attendee totals when a customer completes an order.
However, completing orders is a concern of the "checkout" bounded context.

Modules should have clearly defined _boundaries_ that define how they communicate with other modules. This is achieved
either by _loose_ or _direct_ coupling:

- **Loose Coupling** - the module defines an integration event that it publishes to an event bus. Other modules can
  subscribe to this event, and react to it. This is the preferred approach, as it is loosely coupled and the
  integration event defines the data contract for the coupling.
- **Direct Coupling** - the module directly calls another module via an interface that clearly defines the boundary
  between modules and the data contract. This is less desirable but necessary for some use cases, for example where one
  bounded context requires information from another as an input to the execution of its business logic.

# Entry Points

## Application Layer

The entry point of the bounded context within a module is the _Application Layer_. This defines three entry points to
the business logic:

- **Command Bus** - used to dispatch commands that modify the state of the system.
- **Query Bus** - used to dispatch queries that read the current state of the system.
- **Integration Event Subscribers** - define how the bounded context responds to integration events published by other
  modules, i.e. how it _loosely couples_ to another bounded context.

## Clients

Additionally, this package defines the concept of _Clients_ that define the boundary for _direct coupling_ between
bounded contexts. I.e. a client interface defines the actions that other bounded contexts can perform when directly
coupling to the module that implements the client interface.

Clients do not represent another entry point to the bounded context - they provide an anti-corruption layer for
accessing the bounded context _remotely_ from another context.

This is easy to imagine in a microservices infrastructure. The client internally would submit a request to the
bounded context's microservice (e.g. over HTTP or gRPC), which internally within the receiving controller would dispatch
commands and/or queries in the application layer as the entry point to the business logic.

For a modular monolith, as both bounded contexts exist in the same application, the client internally can dispatch
commands and/or queries directly to the bounded context's application layer. Here it may feel contrived to be using a
client that internally calls an entry point that you could directly call. However, this is important for ensuring
the two bounded contexts are encapsulated and loosely coupled; while also providing a clear boundary via an interface
that would not need to change if the bounded context was moved to a microservice.

# Command Bus

The command bus for a module should be encapsulated via extension of the command dispatcher interface. I.e.:

```php
namespace App\Modules\EventManagement\BoundedContext\Application;

use CloudCreativity\Modules\Bus\CommandDispatcherInterface;

interface EventManagementCommandBusInterface extends CommandDispatcherInterface
{
}
```

Here the generic `CommandDispatcherInterface` is extended to encapsulate the event management's command bus. The
framework layer type-hints the specific `EventManagementCommandBusInterface` when it needs to dispatch a command for
that module, e.g. in a HTTP controller.

For example, in a Laravel controller:

```php
class AttendeeController extends Controller
{
    /**
     * @var EventManagementCommandBusInterface $bus
     * @param Request $request
     * @param string $attendeeId
     * @return \Illuminate\Http\Response
     */
    public function destroy(EventManagementCommandBusInterface $bus, Request $request, string $attendeeId): Response
    {
        $result = $this->bus->dispatch(new RemoveAttendeeCommand(
            IntegerId::from((int) $attendeeId)),
        );

        if ($result->didFail()) {
            throw new \RuntimeException('Not expecting command to fail.');
        }

        return response()->json(null, 201);
    }
}
```

# Query Bus

The query bus for a module should be encapsulated via extension of the query dispatcher interface. I.e.:

```php
namespace App\Modules\EventManagement\BoundedContext\Application;

use CloudCreativity\Modules\Bus\QueryDispatcherInterface;

interface EventManagementQueryBusInterface extends QueryDispatcherInterface
{
}
```

Again, this works in a similar way to the command bus. The generic `QueryDispatcherInterface` is extended to encapsulate
the event management's query bus. The framework layer type-hints the specific `EventManagementQueryBusInterface` when it
needs to dispatch a command for that module, e.g. in a HTTP controller.

For example, in a Laravel controller:

```php
class AttendeeController extends Controller
{
    /**
     * @var EventManagementQueryBusInterface $bus
     * @param Request $request
     * @param string $eventId
     * @return \Illuminate\Http\Response
     */
    public function totals(EventManagementQueryBusInterface $bus, Request $request, string $eventId): Response
    {
        $result = $this->bus->dispatch(new GetAttendeeTotals(
            IntegerId::from((int) $attendeeId)),
        );

        $resource = new AttendeeTotalsJsonResource($result->value());

        return response()->json($resource, 200);
    }
}
```

# Integration Event Subscribers

The final entry-point to the bounded context is defined in the application layer as integration event subscribers.
These define how the bounded context responds to integration events published by other modules.

Typically a bounded context needs to subscribe to integration events when it needs to mutate the state of the system
as a result of this event. This means the typical implementation of the subscriber is to dispatch a command to the
bounded context's command bus.

For example:

```php
namespace App\Modules\EventManagement\BoundedContext\Application\IntegrationEvents;

use App\Modules\EventManagement\BoundedContext\Application\EventManagementCommandBusInterface;
use App\Modules\Checkout\Shared\IntegrationEvents\OrderPaid;

final readonly class OrderPaidSubscriber
{
    public function __construct(private EventManagementCommandBusInterface $bus)
    {
    }

    public function handle(OrderPaid $event): void
    {
        $this->bus->dispatch(new UpdateAttendeeTotalsCommand(
            IntegerId::from($event->eventId),
        ));
    }
}
```
