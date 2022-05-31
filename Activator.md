## Description
_Path: [/Scripts/Level Manager/Internal/Activator.cs](../blob/main/Strung%20Along%20Full%20Unity%20Scene/Assets/Scripts/Level%20Manager/Internal/Activator.cs)_

Base class for Activators.

## Properties

| | Name | Description |
| --- | --- | --- |
| [[LevelManager]] | manager | Reference to the Level Manager. |
| AnimationCurve | curve | Animation curve to modify the movement of Reactors. Only applies to Dynamic Reactors. |
| bool | p1CanActivate | If Player 1 can activate this Activator. |
| bool | p2CanActivate | If Player 2 can activate this Activator. |

## Methods

| | Declaration | Description |
| --- | --- | --- |
| | fireAll(float progress) | Fire all attached Reactors with the given progress level. |
