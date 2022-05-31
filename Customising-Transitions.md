## Overview
To fit with the stageplay theme, a level's objects are physically moved around to signify the switching of one [[scene]] to another. This is split into three phases:
1. Load next level's first [[prop]]s
2. Move the players to next level's spawnpoint
3. Load next level's remaining props

As we can see, there are two options for timing a prop to enter the [[stage]]: before and after the player [[anchor]]s are moved to the new spawnpoint.
### Default Behaviour
By default, the game will load all props `Before` moving the player spawnpoints, and do so by moving them in from the `Top` of the stage.

When unloading the level, all props are moved at once off the `Top` of the stage.
## Changing Timing and Direction
For some props, it might be beneficial or interesting to change their timing and/or the direction they enter and exit the stage. This is done via the [Stage Prop Override](https://github.com/SpyraxianJ/strung-along/blob/main/Strung%20Along%20Full%20Unity%20Scene/Assets/Scripts/Level%20Manager/StagePropOverride.cs) component. This component is placed on the desired Game Object to tell the game to treat it differently to the default values.

Simply drag the script `Assets/Scripts/Level Manager/StagePropOverride.cs` onto the object in the hierarchy and it will allow changing:
* `Stage Move Direction`
  * `Top` (same as default behaviour)
  * `Side` (from the right on entry, to the left on exit)
  * `Bottom`
* Stage Move Timing
  * `Before Puppets` (same as default behaviour)
  * `After Puppets`

For example, a long, low object would look strange entering from the top of the stage. That object could instead be told to enter from the side or the bottom of the stage.

Note that `Stage Move Timing` only applies when the object enters the stage, as all objects exit the stage at once. `Stage Move Direction` applies to both entry and exit.