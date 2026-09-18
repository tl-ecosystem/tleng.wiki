> :warning: Warning `tleng2` is still under development. Big and breaking changes are coming.

## Quick setup of the engine:
It is recommended that everytime you create a game in `Tleng` you create a `Virtual Enviroment`. That is to resolve any conflicts that might arise from namespaces and more (`Tleng` uses `Pygame-CE` which conflicts with `Pygame`).

Here is how to create a `virtual enviroment`:

```bash
python -m venv name_of_your_virtual_enviroment
```

Then you want to activate the `virtual enviroment`:

```bash
source venv/bin/activate
```

Now install the `TLeng` game engine with `pip`:

```bash
pip install tleng
```

Create a directory that is going to host your game files:

```bash
mkdir my_game_name
cd my_game_name
```

After that you can create a `main.py` file:

```bash
touch main.py
your_preferred_editor main.py
```

Import `tleng2` and start developing games!

The suggested file structure in `tleng` is this:
```
app_name/
 |- assets/
 |  |- images/ ...
 |  |- sound/ ...
 |  |- fonts/ ...
 |
 |- src/
 |  |- tleng2/ ... (*)
 |  |- menu.py
 |  |- settings.py
 |  |- level.py
 |  |- ai_movement.py
 |
 |- main.py
```

Explanation:
- An `assets` directory that you can structure as you wish, the structure sgoen in the example is not definitive.
- A `src` directory that contains all the source files of the game, sctipts, scenes etc.
- The `main.py` file exists to setup the entirity of the game at startup. It links all the scenes, specifys the plugins used and more.

(*) If you want to make modifications to the game eninge, then it's recommended that you import all the game engines files into your src folder. 

## Background:
Like any other developer, I find that learning—when done right—is the most rewarding and enjoyable experience. For me, this project has been just that. I’ve always been fascinated by how games work and the complex background processes that power them, all coming together to produce an experience that runs hundreds of times per second. With that curiosity, I started this project with a single goal: to learn the fundamentals and dive as deep as possible into low-level concepts (within the limitations of Python). I began in the summer of 2022, and the project is still in development.

## Implementations:
This game engine implements the Core Idea of an ECS architecture. Meaning that there are `entities`, `components`, `systems`, `worlds`, `schedules`, etc. There's still some leftover inheritance/composition functions/classes that were created before the version `v2.2.0-dev11` but from `v2.2.0-dev12` tleng will only work with the ECS architecture. Meaning core functionality such as renderers, AI, tilemaps, etc will be created with ECS in mind.

Tleng.ecs is written after esper.ecs (python ecs framwork) with a few modifications, and after the naming scheme of bevy (rust game engine).

## Planning:
The only logical planning for this game engine is to be usable, so any issue you (the reader) may find or may want to add, don't hesitate to open an issue for that. Though `tleng2` as suggested by the name, is all the versions of `v2.y.z-(dev/alpha/beta)`, after I am finished with the python part, then will follow the re-write in C++ which then `tleng3` will come, meaning all the versions of `v3.y.z-(dev/alpha/beta)`.  
