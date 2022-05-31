## Description
_Path: [/Scripts/Level Manager/Internal/LevelLoader.cs](../blob/main/Strung%20Along%20Full%20Unity%20Scene/Assets/Scripts/Level%20Manager/Internal/LevelLoader.cs)_

Internal component for handling level transitions, loading and unloading, and resetting levels.

See also: [[LevelManager]], [[LevelLoader.Direction]], [[LevelLoader.Timing]].

## Properties

| | Name | Description |
| --- | --- | --- |
| Action | onLoadComplete | Invoked when a level is finished loading. |
| Action | onUnloadComplete | Invoked when a level is finished unloading. |

## Methods

| | Declaration | Description |
| --- | --- | --- |
| | initPlayerRefs([[StringRoot]] p1Anchor, [[StringRoot]] p2Anchor) | Initialize references to the player [[anchor]] points. |
| | load(List\<GameObject> props, [[Spawnpoint]] p1, [[Spawnpoint]] p2) | Load the given [[prop]]s onto the stage, and move player [[anchor]] points to the given [[Spawnpoint]]s. |
| | unload(List\<GameObject> activeProps) | Unloads all [[prop]]s in the given list. |
| | toggleColliders(GameObject obj, bool res) | Toggles Collider component on the GameObject to res. |
| | toggleActivators(GameObject obj, bool res) | Toggles [[Activator]] component on the GameObject to res. |
| | toggleReactors(GameObject obj, bool res) | Toggles [[Reactor]] component on the GameObject to res. |
| | resetLevel(List\<GameObject> activeProps) | Resets the given list of objects to their initial state when the level was loaded. |