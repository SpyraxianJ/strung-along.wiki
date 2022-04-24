# Mechanics

https://trello.com/b/KSRbLUrQ/production

Strung Along is a game centered around a combination of platforming and puzzle solving in the setting of a cursed [[puppet]] show. To achieve this, players must use [[puppet]] themed mechanics centered around the use of the [[strings]] that bind them to the [[stage]].

## Core Mechanics

As a platformer, Strung Along plays with standard 3D movement mechanics. Players have omni-directional movement with the speed of their movement being effected by both input strength and time committed to the movement. Press down the keys lightly, or leaning slightly in a direction on the controller, will cause the player to walk slowly in that direction. Pushing firmly/holding fully in a direction will cause the [[puppet]] to start running in that direction. Speed will also increase slightly after moving for a brief moment, building momentum as the [[puppet]] moves from a standstill into a run. [[Puppet]]s will have realistic follow through on their animations, with the puppet finishing their movement smoothly into a stop when the player lets go of their input.

Jumping will use similar input strength mechanics to the movement. The height of the players jump will be influenced by the length of the jump input. If the player taps the jump button, the [[puppet]] will only perform a small hop, however, if the player holds the jump button, the [[puppet]] will perform a much higher jump. Similar to the movement, the jump landing will also have a realistic follow through animation. 

The [[puppet]] will have an interact button. This will be a multi-purpose button which can be used to interact with certain [[prop]]s. Some [[prop]]s will be draggable, so in using the interact button, the player can grab them and pull/push them in a fixed direction to help them solve the puzzle in some [[scene]]s. Additionally, there are levers which can be used to manipulate the [[anchor]]s which the [[puppet]]s [[strings]] are attached to. In order to use these levers, the player will press the interact button to have their character pull the lever. In regards to animations, the different interactions players can have using the interact button will have their own animations, such as pulling a lever or pushing/pulling a [[prop]]. When used in a neutral setting, the interact button will cause the player to perform a small grab animation. During the games second and third [[act]], the player will be able to use this to grab their fellow [[puppet]] to make use of the elastic [[strings]] slingshot mechanic. 

There will be a button used for climbing your own strings. As mentioned in the [[strings]] section bellow, players will be able to climb their own [[strings]]. To avoid overusing the interact button, we decided to give climbing its own input.

As the game progresses. a new button will be added to control [[anchor]]s in the games third [[act]]. 

## The Strings:

### Range

The usage and limitations of the [[puppet]]s [[strings]] make up the core mechanics of Strung Along. Each [[puppet]] is bound to their own [[anchor]] point above the [[stage]] via their [[strings]], which restrict their movement around the playable environment. The [[strings]] are only so long, so players can only move a certain distance from their [[anchor]] before they can go no further. This is to encourage the cooperation between the two players, as different [[scene]]s will present the players with different anchor positions and will require the players to work together within their limited range to get each other to their respective goals. These [[anchor]]s can be moved by the players through the use of levers in some of the [[scene]]s as well as during the games final [[act]], where players have some degree of control over their own respective anchor points. Moving these [[anchor]]s around will also move the vicinity that the players can move about in, granting them access to previously inaccessible parts of the stage.

![RangeDiagram](https://user-images.githubusercontent.com/66589884/164910935-61de5ece-11ed-4084-a4d2-6e514668e446.png)

![MovingRangeDiagram](https://user-images.githubusercontent.com/66589884/164910897-5c487231-9ccc-41b9-885c-b7ef476407a6.png)

### Tangling

The players [[strings]] are also capable of tangling together. This will happen when the [[puppet]]s cross over each others [[strings]]. This will shorten the range of both players, further limiting their movement as well as shortening their strings. While on the surface, this may sound like a hinderance, that won't always be the case. There will be situations within some of the [[scene]]s where tangling strings with the other player will be required to solve the puzzle of that [[scene]].

![UntangledDiagram](https://user-images.githubusercontent.com/90430530/164892327-c681adb9-8ee6-46d0-a68c-9d60d8f05ad9.png)

![TangledDiagram](https://user-images.githubusercontent.com/90430530/164892299-2cc02cc7-c116-4f94-b264-674f7e582e31.png)

For example, there is a [[scene]] in [[act]] 1 where the players are required to cross a gap, however the [[strings]] attached to the puppets in this scene are long, so trying to traverse the gap will result in them falling into the hole. To solve this issue, players will be required to deliberately tangle their [[strings]] and each pull a lever, to cross over the gap without falling in. This example demonstrates how tangling can be used in the [[puppet]]s favour as they work to solve the [[scene]]s and complete the game.

### Climbing

Another use for the [[strings]] in Strung Along is climbing. Players will be able to climb their own [[strings]] and perform a small jump off them in order to reach higher platforms. This is balanced through the range mechanics mentioned above. When a player climbs their [[strings]] they will get closer to the [[anchor]], and as a result, have less range of movement. This way, players will need to rely on moving their [[anchor]] directly next to high object in order to reach them when letting go of their [[strings]].

## The Progression

https://trello.com/b/W1ZkVfRE/design

The progression of the game follows the same type of structure as a traditional three [[act]] play. The game is separated into thirds based on the three [[act]] structure, with each puzzle/level within serving as a [[scene]] within the play. Each [[act]] contains a total of eight [[scene]]s, with each concluding with a special [[scene]] with a more advanced puzzle which must be repeated, serving as a type of 'boss level' before the conclusion of the [[act]]. Completing these final [[scene]]s will complete the [[act]] and grant players a new ability which will feature as the primary focus of the puzzles in the following [[act]]. As for the first [[act]], the puzzles will focus on the base mechanics. 

### Act 1

[[Act]] one of the game serves as the introduction to the game, with simple and intuitive puzzles in each [[scene]] that teach the player how to pilot the [[puppet]] they control, as well as use the core string mechanics. The [[scene]]s will focus around basic platforming, climbing your strings, tangling your strings and using the interact button to pull levers and move certain [[prop]]s around. [[Scene]]s in the first [[act]] are intended to be more straightforward to ease the players into the game and its narrative. Thematically, the first [[act]] of the game will take place in a fancy garden, with [[prop]]s consisting of hedges, statues as well as basic garden equipment. The act will conclude with special windmill [[scene]], which when completed, will grant the puppets elastic [[strings]] for use in the following [[act]]s.   

### Act 2

The games second [[act]] will expand on the core mechanics by adding new elastic [[strings]]. These new [[strings]] add the ability to slingshot your fellow [[puppet]] across the stage to reach certain platforms in order to complete each [[scene]]. The way the slingshot mechanic works is through the interact button. Players can grab hold of the other player and pull them away from their [[anchor]]. Once they reach the edge of the range, the [[strings]] for the [[puppet]] being pulled will start to glow and an indicator will appear to help aim the slingshot. Once the [[strings]] are glowing, the player performing the pulling action can let go to slingshot the other [[puppet]] across the [[stage]]. This slingshot mechanic will be the basis for the majority of [[scene]]s within the second [[act]] of the game. The challenge will also increase in the second [[act]], with the puzzles in each [[scene]] being more complicated than the last [[act]]. As for the theming of this [[act]], this one will take place within a large mansion setting. The [[prop]]s in this scene will consist of tables, chairs, stairways and even a chandelier. This [[act]] will conclude with this very chandelier in a big final [[scene]] where the players will need to use their slingshot mechanic to fly into destructible [[prop]]s as they complete the [[scene]]. Completing this [[act]] will grant the [[puppet]]s the ability to control their own [[anchor]] points and the ability to grapple using their [[strings]].  

### Act 3

[[Act]] three is the final [[act]] of the game, and focuses on the use of the new grappling mechanic as well as the ability for the player to move their own [[anchor]] point.

The [[scene]]s in this act have the most difficult and complex puzzles in the game and center around the new mechanics mentioned above. 

# Programming

https://trello.com/b/0mSyUk3q/programming

Currently, the main priority for the programmers developing strung along is working on 'minimum viable product' features, the features that are required in order for the game to be playable. Along with this, we also have some programmers working on refactoring old code and maintaining it's readability, this will ensure that we will be able to add, change and remove sections of code in the future with as little difficulty as possible. This allows the team to have the ability to make minor changes to the design without too many complications.

### Character Controller

The character controller is an easily adaptable controller that controls the [[puppet]]s and currently contains a large number of exposed inspector variables and features, this will allow for designers to modify based on design requirements and playtest feedback.

![CharacterControlledr](https://user-images.githubusercontent.com/66589884/164910241-753a41ba-0acd-4e69-b603-bd0fb5c40c24.PNG)

The physics for the [[puppet]]'s [[strings]] is currently in development and a high priority.

Additionally, we are also experimenting with a root motion based controller. This controller features a different style of movement that integrates animation directly into the control of the [[puppet]], which we are currently considering as a potential direction for the controller.

![RootMotion](https://user-images.githubusercontent.com/66589884/164910264-e9c0814f-5c30-484c-896e-e8f269f355bc.PNG)

### Input System

The input system is a flexible system built upon Unity's new input manager, which permits for complete control over the inputs being sent to the character controller, allowing it to be compatible with both keyboard and controllers.

It also grants for an easy way to create the new inputs which will be required in the future, such as, grabbing and interacting with [[prop]]s and levers.

Aside from some minor additions, the input system is currently completely stable and functional. More features will be added and adjusted as requirements change throughout production.

### Level Manager

The level manager is an important system that allows for the changing of [[scene]]s within each [[act]] by activating/deactivating game objects and moving said game objects. These objects include; [[anchor]] points and [[prop]]s, and with this system it will be possible to move them around to their required locations, along with being able to trigger the changing of said [[scene]]s.

![LevelManager](https://user-images.githubusercontent.com/66589884/164910289-715edfcd-889f-48c4-a9af-81ea58baa74a.png)

The level manager does this in a highly modular way that requires no unity inspector-based referencing, this ensures it is easy for designers to create and modify [[scene]]s without hassle.

### Pausing and UI

Pausing is currently integrated with the input system and also contains a UI element that displays when the game is or isn't paused.

![Pause](https://user-images.githubusercontent.com/66589884/164910299-0afced48-9490-45dd-ada0-32a658dd38e6.PNG)

While not a time-sensitive priority, we are also working on Unity scene-to-scene transitions to move the player from the title screen to the gameplay.

Main Pages:
-

- [[Home]]
- [[The Team]] 
- [[The Platform]]
- [[Brand Identity and Intended Audience]]
- [[Schedule]]
- [[Narrative]]
- [[Concept Art/Ideation]]
- [[Music and SFX Ideation]]