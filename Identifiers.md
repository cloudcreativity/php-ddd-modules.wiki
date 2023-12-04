# Working with Identifiers

As described in the [Entities and Aggregate Roots](./Entities-and-Aggregate-Roots) section, our domain layer must
type-hint identifiers using an `IdentifierInterface`. This prevents coupling between the domain layer and the
persistence layer. If an entity type-hinted its identifier as an integer, it would be coupled to the persistence layer
as it exposes the fact that the entity is persisted using an auto-incrementing integer identifier. This coupling is the
wrong way round: the infrastructure layer should be coupled to the domain layer, not the other way round.

However, the use of this interface does present a problem: how does the infrastructure layer work with a generic
identifier interface when it has explicit knowledge of what type of identifiers are used for each entity? For example,
if the `User` entity is persisted with an auto-incrementing integer identifier, how does the `UserRepositoryInterface`
concrete class know that it has received an integer id with the `User` entity?

This package solves this problem by providing concrete implementations for each of the identifier types that could be
received:

- `IntegerId`
- `StringId`
- `Uuid`
- `Guid` - used for polymorphism.

These are described in more detail below. However, the important thing to note is that these concrete implementations
has a static `from()` method that can be used to ensure the supplied identifier is of the correct type. This is useful
wherever you need to work with identifiers in a way the expects a specific type.

## Integer Identifiers

Create an integer id as follows:

```php
use CloudCreativity\Modules\Toolkit\Identifiers\IntegerId;

$id = new IntegerId(123);
```

For example, in a repository you might use this as follows:

```php
class UserRepository implements UserRepositoryInterface
{
    // ...

    public function create(User $entity): void
    {
        $id = $this->store($this->mapper->toDatabaseRow($entity));

        $entity->setId(new IntegerId($id));

        return $entity;
    }
}
```

Use the `IntegerId::from()` method where you receive an identifier and need to ensure it is an integer id:

```php
class UserRepository implements UserRepositoryInterface
{
    // ...

    public function update(User $entity): void
    {
        $id = IntegerId::from($entity->getId());

        $values = $this->mapper->toDatabaseRow($entity);
        $values['id'] = $id->value;

        $this->store($values);

        return $entity;
    }
}
```