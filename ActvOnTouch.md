## Description
_Path: [/Scripts/Level Manager/ActvOnTouch.cs](../blob/main/Strung%20Along%20Full%20Unity%20Scene/Assets/Scripts/Level%20Manager/ActvOnTouch.cs)_ -
_Inherits from: [[Activator]]_

Fires [[Reactor]]s when the attached GameObject is physically touched by a valid body.

## Properties

| | Name | Description |
| --- | --- | --- |
| List\<Collider> | extraActivators | Colliders that can activate as well as the players. (Optional) |
| float | activationTime | Required time touching to fire. 0 for instant. |
| float | resetTime | Required time touching to reset, or "cool down". 0 for instant. |
| bool | accumulative | Speeds up activation time if multiple valid bodies are touching. For example, two players touching at once would make a 2 second activation time take 1 second. |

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