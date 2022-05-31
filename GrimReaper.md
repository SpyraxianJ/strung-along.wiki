## Description
_Path: [/Scripts/Level%20Manager/Internal/GrimReaper.cs](../blob/main/Strung%20Along%20Full%20Unity%20Scene/Assets/Scripts/Level%20Manager/Internal/GrimReaper.cs)_

Internal component responsible for handling killing and respawning the players.

See also: [[ReactKill]].

## Properties

| | Name | Description |
| --- | --- | --- |
| ParticleSystem | deathParticle | Particles to play when killing a player. |
| float | deathWait | Time to wait in seconds after a player is killed. Let them mourn alright?! |
| ParticleSystem | respawnParticle | Particles to play when respawning a player. |

## Methods

| | Declaration | Description |
| --- | --- | --- |
| | kill([[PuppetController]] pup) | Kill a puppet. |
| | respawn([[PuppetController]] pup) | Respawn a puppet. |