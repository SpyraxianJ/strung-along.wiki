## Overview
A big part of the game is interacting with the stage to cause things to happen. Pressing a button, pulling a lever, pushing a box, these are all actions the player can do that a [[scene]] can react to, for example by moving an object or changing the color of something.

Interactions in Strung Along have been developed in a modular way that splits interaction into two parts: **activating** and **reacting**.
### [[Activator]]
An activator is a component that can be placed on a [[prop]] to cause it to "activate" when a certain condition is met. This condition could be a player touching it, or when it is turned a certain amount, or every few seconds.

On it's own, an activator does not do anything. It simply defines what must be done to make _something_ happen, and that _something_ we define with a...
### [[Reactor]]
A reactor component is the second half of the interaction, and is the "action" that we want to take when the activator is... activated. This could be moving a target prop, causing a particle effect, or killing a player.

All Activator and Reactor components are located in `Assets/Scripts/Level Manager/`.

For explanations on each Activator and Reactor, refer to the wiki pages for each on the sidebar.
## Putting it together
Thus an interaction in the game is defined by an Activator component and a Reactor component placed on the same [[prop]]. A simple example would be the [[ActvOnTouch]] activator followed by the [[ReactMove]] reactor. As you could guess, this will cause the prop to activate when it's touched, and the action it takes is moving another prop. With just two components, we can make a button the player must jump on, that lifts a gate upward so the player can pass.

[[ReactMove]] could be switched for another Reactor, such as [[ReactColor]], to cause the action to change but still activate when touched.
![ActvOnTouch example](https://user-images.githubusercontent.com/102423203/171153499-9fb1ebff-4d15-43d4-b08c-b5466ba5f6e7.PNG)
## Restrictions
* Activators link themselves to any Reactors below them in the component list, and stop when another Activator is found.
  * A prop can have multiple Activators and Reactors, and the order decides which Activator fires which Reactors.
  * Note that component order is flipped around on Model Prefabs and only Model Prefabs, so Activators and Reactors must be added in the opposite order you want. I'm going to Unity HQ to punch somebody
* A single Activator can fire multiple Reactors.