## Overview
A big part of the game is interacting with the stage to cause things to happen. Pressing a button, pulling a lever, pushing a box, these are all actions the player can do that a [[scene]] can react to, for example by moving an object or changing the color of something.

Interactions in Strung Along have been developed in a modular way that splits interaction into two parts: **activating** and **reacting**.
### [[Activator]]
An activator is a component that can be placed on a [[prop]] to cause it to "activate" when a certain condition is met. This condition could be a player touching it, or when it is turned a certain amount, or every few seconds.

On it's own, an activator does not do anything. It simply defines what must be done to make _something_ happen, and that _something_ we define with a...
### [[Reactor]]
A reactor is the second half of the interaction, and is the "action" that we want to take when the activator is... activated. This could be moving a target prop, causing a particle effect, or killing a player.
## Putting it together
So an interaction in the game is defined by an Activator component and a Reactor component placed on the same [[prop]]. A simple example would be the [[ActvOnTouch]] activator followed by the [[ReactMove]] reactor. As you could guess, this will cause the prop to activate when it's touched, and the action it takes is moving another prop. With just two components, we can make a button the player must jump on, that lifts a gate upward so the player can pass.