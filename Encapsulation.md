# Concept

When implementing a domain-centric module, one of the key patterns to follow is _encapsulation_. This ensures there are
defined entry-points to the module, and none of its internal concerns or implementation semantics are exposed to the
outside world.

This enforces a clean architecture, ensuring that modules are loosely coupled. However, it is also important because it
lowers the cognitive load on developers working with the module. Encapsulation means a module is easy to reason about,
because the developer only needs to think about the module _itself_, not the outside world.

This chapter describes how to encapsulate the module, the defined entry points, and how loose coupling with other
modules works.

# Entry Points

The entry point of the bounded context within a module is the Application Bus - used to dispatch commands that modify
the state of the system, and queries the read the current state. To reflect this, the application bus is split into
a command dispatcher and a query dispatcher.

## Command Dispatcher

The command dispatcher for a module should be encapsulate via extension of the command dispatcher interface. I.e.:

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
    public function destroy(EventManagementCommandBusInterface $bus, Request $request, string $attendeeId)
    {
        $result = $this->bus->dispatch(new RemoveAttendeeCommand(IntegerId::from((int) $attendeeId));

        if ($result->didFail()) {
            throw new \RuntimeException('Not expecting command to fail.');
        }

        return response()->json(null, 201);
    }
}
```

## Query Dispatcher

The query dispatcher for a module should be encapsulate via extension of the query dispatcher interface. I.e.:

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