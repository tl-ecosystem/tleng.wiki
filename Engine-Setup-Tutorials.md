## Quick setup

It is recommended that everytime you create a game in `Tleng` you create a `Virtual Enviroment`. That is to resolve any conflicts that might arise from namespaces and more (`Tleng` uses `Pygame-CE` which conflicts with `Pygame`).

Before creating a venv let's create a directory that is going to host your game files:

```bash
mkdir my_game_name
cd my_game_name
```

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

After that you can create a `main.py` file:

```bash
touch main.py
your_preferred_editor main.py
```

Import `tleng2` and start developing games !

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

> (*) If you want to make modifications to the game eninge, then it's recommended that you import all the game engines files into your src folder. 

Explanation:
- An `assets` directory that you can structure as you wish, the structure sgoen in the example is not definitive.
- A `src` directory that contains all the source files of the game, sctipts, scenes etc.
- The `main.py` file exists to setup the entirity of the game at startup. It links all the scenes, specifys the plugins used and more.

After you are done with the setup you can start with [this](https://github.com/tl-ecosystem/tleng/wiki/Engine-Starter-Tutorial) tutorial!

## Setting up from source

- Create your game directory which will host the game scripts and assets. And clone the Tleng Game engine repository locally
    ``` bash
    $ mkdir my_game
    $ git clone https://www.github.com/tl-ecosystem/tleng.git
    ```    
- Create a symbolic link inside `my_game` from the tleng repo:
    ```bash
    $ ln -r -s ./tleng/tleng2 ./my_game/src
    ```
- Change to the game directory
    ``` bash
    $ cd my_game
    ```
- Create a virtual python enviroment and then activate it:
    ```bash
    $ python -m venv venv
    ```
    - linux
    ```bash
    $ source ./venv/bin/activate
    ```
    - Windows
    ```bash
    $ .\venv\Scripts\Activate.ps1
    ```
- Download the requirements of the tleng game engine in your venv:
    Using pip:
    ```bash
    $ pip install -r requirements.txt
    ```
    Using your package manager manually (apt, dnf, pacman ...):
    ```bash
    $ sudo 'your-package-manager' install pygame3-'your-package'
    ```
- And start developing games !

After you are done with the setup you can start with [this](https://github.com/tl-ecosystem/tleng/wiki/Engine-Starter-Tutorial) tutorial!

## Setting up from package
- Create a directory that is going to host your game files:
   ```bash
   mkdir my_game_name
   cd my_game_name
   ```

- Create a virtual enviroment:
   ```bash
   python -m venv name_of_your_virtual_enviroment
   ```

- Then you want to activate the `virtual enviroment`:
   ```bash
   source venv/bin/activate
   ```

- Now install the `TLeng` game engine with `pip`:
   ```bash
   pip install tleng
   ```

   You can also download from the attached packages in the releases by doing:
   ```bash
   $ pip install tleng-x.y.z.(dev/alpha/beta).tar.gz
   ```
   or:
   ```bash
   $ pip install tleng-x.y.z.(dev/alpha/beta)-py3-none-any.whl
   ```


- After that you can create a `main.py` file:
   ```bash
   touch main.py
   your_preferred_editor main.py
   ```

- And start developing games !

After you are done with the setup you can start with [this](https://github.com/tl-ecosystem/tleng/wiki/Engine-Starter-Tutorial) tutorial!

## Preferred file structure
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

> (*) If you want to make modifications to the game eninge, then it's recommended that you import all the game engines files into your src folder. 

Explanation:
- An `assets` directory that you can structure as you wish, the structure sgoen in the example is not definitive.
- A `src` directory that contains all the source files of the game, sctipts, scenes etc.
- The `main.py` file exists to setup the entirity of the game at startup. It links all the scenes, specifys the plugins used and more. 