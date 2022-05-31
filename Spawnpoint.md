## Description
_Path: [/Scripts/Level Manager/Internal/Spawnpoint.cs](../blob/main/Strung%20Along%20Full%20Unity%20Scene/Assets/Scripts/Level%20Manager/Internal/Spawnpoint.cs)_

Internal component for defining the initial position players are moved to for each level. String properties can also be set on a per-level basis. Relevant wiki page: [[Defining Levels]].

See also: [[PuppetStringManager]], [P1 Spawnpoint.prefab](../blob/main/Strung%20Along%20Full%20Unity%20Scene/Assets/Prefabs/Level/P1%20Spawnpoint.prefab), [P2 Spawnpoint.prefab](../blob/main/Strung%20Along%20Full%20Unity%20Scene/Assets/Prefabs/Level/P2%20Spawnpoint.prefab).

## Properties

| | Name | Description |
| --- | --- | --- |
| bool | isPlayer2 | Whether this spawnpoint is for Player 1 (false) or Player 2 (true). |
| bool | elasticString | Whether the string is elastic for this level. |
| float | stringLength | The string length to use for this level. |