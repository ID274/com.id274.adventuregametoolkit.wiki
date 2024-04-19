# _**Adventure Game Toolkit**_
# _**User Guide**_

**Features:**

Dialogue System

Inventory System

Environment Interactions (Item pickups etc)

Physics-based Puzzle

Point-and-click Movement System with Obstacle Avoidance

Runtime Map Generation System

**Dialogue System**

The dialogue system can be used to give NPCs a dialogue body, as well as a name and 2 dialogue options for the player. The text appears over time and can be sped up with a button in the dialogue menu.

To change the body of the dialogue or the options available to the player, head to the “DialogueMenu” game object, and edit the “Dialogue Content” and “Dialogue Choice 1”/ “Dialogue Choice 2”. Make sure that the index is the same for all 3 - if you want options for the first dialogue, the dialogue content needs to be of index 0, as well as the two dialogue choices.

**Inventory System**

The inventory system allows you to create scriptable objects by the name of "Item". These are used either as quest rewards or as just regular items that can be in the player's inventory. For quest rewards, make sure to reference the corresponding item in the corresponding quest in the inspector. The "ItemPickup" is a script for player's environment interaction with items. In the sample scene, it is used for the berry bushes that disappear and add a berry to the player's inventory on collision with the player.

**Physics Puzzle**

The physics-puzzle revolves around using the "a" and "d" keys on the keyboard to rotate a maze. This will allow the ball to pass through the maze, and complete the corresponding quest when it collides with the finish line.
