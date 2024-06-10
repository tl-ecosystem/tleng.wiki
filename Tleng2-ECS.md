Tleng2 has a standalone implementation of the ECS (Entity Component System) architecture.

```python
from tleng2.ecs import *
```

Tleng2.ECS documentation:

## World
You need to create a world to do anything using the ECS functionality. 
Think of the world as the place that every component, entity and system are stored for them to interact with each other.

Example code:
```python
world = tleng2.World()
```

## Entities
Entities are basic `int` values (you can think of them as Ids).

- ### `world.spawn(*components) -> None`
Example code:
```python3
entity = world.spawn()
```

- ### `world.despawn(entity, immediate: bool=False) -> None`
Entities in the world just get moved into a list for future deletion.

Example code:
```python3
world.despawn(entity)
```

With the immediate set to true you can.

Example code:
```python3
world.despawn(entity, immediate=True)
```

## Components 
- ### `@component` 
In TLeng2.ECS it's basically a `@dataclass`.

Example code:
```python3
@component # == @dataclass
class Transform:
    x: float
    y: float
    w: int
    h: int
    rot: float
```

## Systems

- ### `System`
To create a `system`, you must create a class and inherit from the `System` class:
```python3
class Movement(System):
    def update(self):
        ...
```
    