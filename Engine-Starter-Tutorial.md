# First Script!
I hope before you came here you read through the setup tutorial and also read the file structure of the engine, as that is what I will be using in my code examples here as well.

Every `tleng2` project has it's own main.py file that initializes the `App` object in which we declare which scenes we want to run, what scene the game will begin with, what plugins the game has. 

Due to the different implementation that the game engine had before switching to `ECS`, there are still some functions that play a critical role on how you initialize your game (don't worry though, they are planned to be removed).

## Imports!
Let's assume that we have a scene in a file named `menu.py` and another scene in the file named `game.py` (these files are in the `./src` directory)
We are going to begin our `main.py` by importing `pygame`

```python
import pygame # remember that we use pygame-ce, not pygame
```

Next we will import the whole `tleng2` engine:

```python
from tleng2 import * # kind of a bold move to use an asterisk
``` 

After we have imported the packages and the engine you are going to use let's import the scenes we created in the `./src` directory:

```python
from src.menu import menu_scene
from src.game import game_scene
```

(*scenes imported from files should be typically on variable only)

Well we finished with our imports that's for sure, now let's move to the next step!

## Setting up the window!
Due to the nature of `pygame-ce` (and it's yet to be matured `Window` class) tleng2 uses a very simple way of creating windows!
To set the resolution of your window you must use the `update_bresolution` method from the `GlobalSettings` class. To load the displays (there are two displays, one is for rendering and the other is the window itself. Done to support proper pixel art). If you want to set the caption of the Window you can by using the method `set_caption` from the `EngineMethods` class. All and all these lines sequentially look like this:

```python
GlobalSettings.update_bresolution((1280,720))
RendererMethods.load_displays()
EngineMethods.set_caption("My first game in tleng2!")
```

You can also control the default framerate of the game by typing:
```python
GlobalSettings._fps = 60
``` 

You can also enable the debug functionality useful only if you used `debug_print`s in your codebase.
```python
GlobalSettings._debug = True # it is False by default
```

## Setting Up the App!
Let's create a protection for accidental invocation of the main script.

First let's create a `main` function that returns nothing:
```python
def main() -> None:
    ...
```

After that we are going to create an `if` clause that calls the `main()` function if and only if the user invokes the script:
```python 
if __name__ == "__main__":
    main()
```

After creating the `main` function we can populate it with the initialization of the game class. Let's create a game object.
```python
game = App()
```

After that we must specify what plugins will be used in our game:
```python
game.use_plugins(
    tleng_base_plugin
)
```

Then we must must also type the scenes that our game will have:
```python
game.load_scenes(
    start_with='menu'
    menu=menu_scene
    game=game_scene
)
```

And finally to start our game you must run:
```python
game.run()
```