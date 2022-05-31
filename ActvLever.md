## Description
_Path: [/Scripts/Level Manager/ActvLever.cs](../blob/main/Strung%20Along%20Full%20Unity%20Scene/Assets/Scripts/Level%20Manager/ActvLever.cs)_ -
_Inherits from: [[Activator]]_

Fires [[Reactor]]s when the the GameObject is turned a certain amount.

Currently, this causes an object to turn automatically when a player is standing inside it.

See also: [Lever Cube.prefab](https://github.com/SpyraxianJ/strung-along/blob/main/Strung%20Along%20Full%20Unity%20Scene/Assets/Prefabs/Level/Lever%20Cube.prefab).

## Properties

| | Name | Description |
| --- | --- | --- |
| float | rotationToActivate| Target rotation the lever will fire at, in Euler degrees. 90 for quarter-turn, 180 for half-turn etc. |
| float | activationTime | Required time turning to reach the target rotation. |
| float | resetTime | Time it takes to rotate back after being turned. |

| | Name | Inherited From |
| --- | --- | --- |
| [[LevelManager]] | manager | [[Activator]] |
| AnimationCurve | curve | [[Activator]] |
| bool | p1CanActivate | [[Activator]] |
| bool | p2CanActivate | [[Activator]] |

## Methods

| | Declaration | Inherited From |
| --- | --- | --- |
| | fireAll(float progress) | [[Activator]] |