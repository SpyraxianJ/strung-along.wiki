## Overview
Levels, or [[scene]]s, in Strung Along are defined simply by creating an empty [[act]] GameObject named `act#` in the Unity hierarchy of the scene, and creating children of that object for each "level". Objects, or [[prop]]s, are then placed as children under _that_ object to create the level. Thus a basic functional hierarchy could look like this:
* LevelManager
* act1
  * 1
    * platform
    * hazard
    * etc...
  * 2
  * 3
* act2
  * 1
  * 2

In this situation, the game will load levels starting with `act1 > 1`, run through all 5 levels to `act2 > 2`, then end the game.
## Restrictions
* `act` must be followed by a number in the range `1-9`, without spaces.
* The game will try to load any non-child object whose name begins with `act`. Avoid naming objects `act` if they aren't an act.
  * It's fine to name a child object act.
* An act can have any number of children and thus any number of levels.
* Levels do not have to be numbered like `1`, `2`, `3` etc. in the hierarchy, and can in fact have any name you want. (It's just a bit clearer if you number them.)
  * The game will load levels in the order they are placed under their parent act.
## Requirements for a functional level
A level requires a certain selection of objects to be functional. These include win conditions and spawnpoints. The game will throw errors in the Unity console if any of these requirements are missing, but will attempt to run anyway. Keep an eye on the console when building levels to make sure you don't miss something!

At minimum a level must include these objects, which for ease of use are [set up as prefabs](https://github.com/SpyraxianJ/strung-along/tree/main/Strung%20Along%20Full%20Unity%20Scene/Assets/Prefabs/Level) in `Assets/Prefabs/Level`:
* P1 [[Spawnpoint]]
* P2 [[Spawnpoint]]
* P1 [[Goal]]
* P2 [[Goal]]
## Testing
The `LevelManager` GameObject in the hierarchy has an option for loading a test level, and a reference field to define the test level. When both of these are set, the game will instead DISABLE all acts that it otherwise would have loaded, and load only the defined test level. A test level does not require being part of an act and can exist in the hierarchy on it's own.

If the test level reference is set but the option is unticked, the test level will be disabled. This easily allows switching between the test level and the rest of the levels by ticking and unticking the option.