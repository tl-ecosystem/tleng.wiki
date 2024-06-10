Tleng2 has a standalone implementation of ECS.

```python
from tleng2.ecs import *
```

Tleng2 ECS documentation:

## World
- To create a `world` write:
```python
world = tleng2.World()
```
## Entities
- Entities are basic `int` values called Id.

- ### `world.spawn() -> None`
Creates
```python3
entity = world.spawn()
```

- ### `world.despawn(entity, immediate:bool=False) -> None`
Entities in the world just get moved into a list for future deletion:
```python3
world.despawn(entity)
```

With the immediate set to true you can 
```python3
world.despawn(entity, immediate=True)
```

## Components 
- ### `@component` 
In tleng2 ECS it's basically a `@dataclass`:
```python3
@component
class Transform
    x: float
    y: float
    w: int
    h: int
    rot: float
```

## Systems

- ### `System`
To create a system you must create a class and inherit from the `System` class:
```python3
class Movement(System):
    def update(self):
        ...
```
    