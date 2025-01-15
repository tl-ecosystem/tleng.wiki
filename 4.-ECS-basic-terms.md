## What is the ECS architecture:

An ECS architecture, standing for Entity Component System, is a solution that aims to separate data from the logic. Hence the naming scheme, the separated data are the Components, the logic is the Systems and the Components can be grouped together to form an Entity. If an ECS architecture is done correctly there is a performance increase and most important cleaner and easier to understand code.


## Tleng2 has a standalone implementation of the ECS (Entity Component System) architecture.

There are two ways to import the Tleng2.ECS into your project, either explicitly or implicitly. If you do it implicitly, you need to type ECS in front of every function or class that is documented here.

```python
from tleng2.ecs import *
# or
from tleng2 import * 
```


## World
You need to create a world to do anything using the ECS functionality. 
Think of the world as the place that every component, entity and system are stored for them to interact with each other.

Example code:
```python
world = tleng2.World()
```

## Entities
Entities are basic `int` values (you can think of them as Ids).

- ### world.spawn()
   `world.spawn(*components) -> int`

   Spawns an Entity with the Components that you pass, then it return the Id of the Component.

   Example code:
   ```python3
   entity = world.spawn(
       Transform(),
       Image(),
   )
   ```

- ### world.despawn()
   `world.despawn(entity, immediate: bool=False) -> None`

   To despawn an Entity you need to pass the Id of an entity. Entities in the world just get moved into a list for future deletion.

   Example code:
   ```python3
   world.despawn(entity)
   ```

   With the immediate set to true you can immediately despawn entities.

   Example code:
   ```python3
   world.despawn(entity, immediate=True)
   ```

## Components 
- ### @ecs.component 
   In TLeng2.ECS it's basically a `@dataclass`.

   It stores data.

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

- ### System()
   To create a `system`, you must create a class and inherit from the `System` class. You can query 1 or more components with self.world.query():

   ```python3
   class Movement(System):
       ...
   ```
   Every time you create a System you must specify what parameters it's going to use as annotated arguments in the parameters method:

   ```python3
   class Movement(System):
       def parameters(self, world: World) -> None:
           self.world = world
   ```

   To implement it's behavior you must populate the `update()` method:

   ```python3
   class Movement(System):
       def parameters(self, world: World) -> None:
           self.world = world

       def update(self):
           components = self.world.fast_single_query(
               Transform
           )
           for entity, transform in components:
               # do something to the transform component of every entity
   ```

## Schedule

- ### Schedule()
   It creates an Object of type Schedule, it stores the Systems into a list in an sorted array according to the priority of each system.
   ```python3
   schedule = Schedule()
   ```

   - ### Schedule.add_systems()
      `add_systems(self, *systems) -> None`
      
      You can add as many systems as you want, they are later sorted according to the priority of each system.
      ```python3
      schedule.add_systems(
          EnemySystem(),
          AnimationSystem(5),
          MovementSystem(2),
          LightSystem(),
      )
      ```
      Output of the schedule order: `[AnimationSystem, MovementSystem, EnemySystem, LightSystem]`

   - ### Schedule.init()
      `init(self, parameters: dict[type, _Any]) -> None:`
      It initializes every system parameters method with the parameters passed as an argument in the `init` method.

      Example Parameters
      ```python3
      params = {
          World: World(),
          Events: Events(),
          GlobalProperties: GlobalProperties(),
               
      }
      ```


## Query
The query keyword is usually called inside the system to query all the components for them to be processed.
   - ### world.query()
      `query(self, *component_types: Component, has: tuple[Component] = (), without: tuple[Component] = ()) -> Iterable[tuple[int,list[Component]]]:`

      It queries components the list of components_types that are found in entities. 

      If you also want an entity to have an additional component but you don't want to query it, use `has = [Alive]`

      If you want an entity to not have a certain component, use `without = [Dead]`

      Example code:
      ```python3
      self.world.query(
          Transform,
          Animation,
          has = [Alive],
          without = [Dead]
      )
      ```
      Best suited when you need to find multiple components.

   - ### world.fast_query()
      `fast_query(self, *component_types: Component,) -> Iterable[tuple[int, list[Component]]]:`

      It queries only components the list of components_types that are found in entities. It's a stripped down version of `world.query()`.

      Example code:
      ```python3
      self.world.fast_query(
          Transform,
          Animation,
      )
      ```

      Best suited when you need to find multiple components.

   - ### world.single_fast_query()
      `single_fast_query(self, component_type: Component) -> Iterable[tuple[int, Component]]:`

      It queries only one component that is found in entities. It's a stripped down version of `world.fast_query()`.

      Best suited when you need to find one component.

      Example code:
      ```python3
      self.world.single_fast_query(Transform)
      ```

## Scenes
   - ### SceneComp
      `SceneComp(world: World, scheduler: Schedule)`
      In tleng2 when you create a scene you are creating a component that has a `World` object and a `Schecule` object:
   
      Example Code:
      ```python
      menu_scene = ScenesComp(
          world,
          schedule
      )
      ```

## App
Where the engine runs and handles the scenes in the game.

To initialize `App()`:
```python
game = App()
```
   - ### App.use_plugins()
      `App.use_plugins(*plugins: _Callable[[_Any],None]) -> None`
      
      You tell the `app` what plugins you want to use. To use the tleng2 engine you must use it's plugin named `tleng_base_plugin`.

      Learn how to create tleng2 plugins [here](https://github.com/tl-ecosystem/tleng/wiki/Tleng2-How-to-Create-plugins)
   
      Example Code:
      ```python
      game.use_plugins(
          tleng_base_plugin,
          # any other plugin that you want to use
      )
      ```
    
   - ### App.load_scenes()
       `App.load_scenes(start_with: str, **scenes: SceneComp) -> None`
       
       Load the `scenes` that the game will use. The scenes are loaded inside the app's `ScenesManager`.

       The `start_with` argument is the name of the `scene` that you want the game to start with. The names of the scenes are given when calling this method. Don't forget that the `menu_scene` scenes are all `SceneComp` components!

       Example Code:
       ```python
       game.load_scenes(
           start_with = 'menu',
           menu = menu_scene,
           settings = settings_scene,
           levels = levels_scene
       )
       ```

   - ### App.add_systems()
       `App.add_systems(**systems: Any) -> None`

       Used for plugins.

       You can add default systems to the whole app (every scene registered in app). An example could be that you can say `add_systems(Renderer)` and the `Renderer` will be added to every `Schedule` of every `SceneComp` registered in `App`.

       Example Code:
       ```python
       game.add_systems('Renderer',
           Renderer(-1),
           SpriteStacker(),
           Animations()
       )
       ```

   - ### App.add_properties()
       `App.add_properties(*properties: Any) -> None`

       Used for plugins.

       `Properties` in the `app` work exactly like the `Resources` of a `World`, the differences are the scope of these `components`. The scope of `Resources` is only to the World that they are registered in, while the scope of `Properties` is to every `SceneComp` registered in the `App`.

       Example Code:
       ```python
       game.add_properties(
           FpsComp(2000),
           GameState('running'),
       )
       ```

   - ### App.register_events()
       `App.register_events( *events_types: type) -> None`
       
       Used in plugins.

       Registers the Events that are going to be used in the `App` inside `Properties`

       Example Code:
       ```python
       app.register_events(
           *default_events_bundle(),
           CollisionEvent,
       )
       ```

   - ### App.injection_parameters()
       `App.injection_parameters(*parameters: Any) -> None`

       Used in plugins.

       What parameters should the `App` be able to inject to the parameters method of the `Systems`. Parameters should not be types!

       ```python
       app.injection_parameters(
           app.world,
           app.properties,
           app.scenes_manager,
           events
       )
       ```

