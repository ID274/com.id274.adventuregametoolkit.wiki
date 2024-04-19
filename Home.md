# **Adventure Game Toolkit - _User Guide_**

**Features:**

* Dialogue System

* Inventory System

* Quest System

* Environment Interactions (Item pickups etc)

* Physics-based Puzzle

* Point-and-click Movement System with Obstacle Avoidance

* Runtime Map Generation System

**Dialogue System**

The dialogue system can be used to give NPCs a dialogue body, as well as a name and 2 dialogue options for the player. The text appears over time and can be sped up with a button in the dialogue menu.

To change the body of the dialogue or the options available to the player, head to the “DialogueMenu” game object, and edit the “Dialogue Content” and “Dialogue Choice 1” and “Dialogue Choice 2”. Make sure that the index is the same for all 3 - if you want options for the first dialogue, the dialogue content needs to be of index 0, and the same index for both of the dialogue choices.

![image](https://github.com/ID274/com.id274.adventuregametoolkit/assets/158279241/fb554a65-5343-4828-8d12-b4bb60c5f621)

![image](https://github.com/ID274/com.id274.adventuregametoolkit/assets/158279241/1e428557-30c0-4dd2-bea0-b9dadc3a331b)

Corresponding Scripts:
* DialogueScript.cs



**Inventory System**

The inventory system allows you to create scriptable objects by the name of "Item". These are used either as quest rewards or as just regular items that can be placed in the player's inventory. For quest rewards, make sure to reference the corresponding item in the corresponding quest in the inspector. The "ItemPickup" script is a script for player's environment interaction with items. In the sample scene, it is used for the berry bushes that disappear and add a berry to the player's inventory on collision with the player. To create new Items, right mouse click on in the assets folder, hover over create and click "Item" - now you can change the values of your created item to whatever you need.

![image](https://github.com/ID274/com.id274.adventuregametoolkit/assets/158279241/bac08947-6f76-4703-9d12-d28d76e89644)

![image](https://github.com/ID274/com.id274.adventuregametoolkit/assets/158279241/e20af3f3-98ec-46d4-b0c1-1ace65456677)

Corresponding Scripts:
* Item.cs
* ItemPickup.cs
* InventoryManager.cs



**Physics Puzzle**

The physics-puzzle revolves around using the "a" and "d" keys on the keyboard to rotate a maze. This will allow the ball to pass through the maze, and complete the corresponding quest when it collides with the finish line. In the sample scene, it is accessed by going through the door after receiving a quest to complete the physics puzzle.

![image](https://github.com/ID274/com.id274.adventuregametoolkit/assets/158279241/d7818805-7678-46bb-968e-8060c9b5d1b7)

![image](https://github.com/ID274/com.id274.adventuregametoolkit/assets/158279241/d39d38c9-c56f-4482-92d7-bb0ee6c0e35c)

Corresponding Scripts:
* PuzzleDoor.cs
* PuzzleScript.cs



**Quest System**

The quest system uses scriptable objects for quests that hold variables "Quest ID", "Quest Name", "Quest Description", "Quest Complete" and "Item". These can be created/deleted/edited at will. To create them, right mouse click on in the assets folder, hover over create and click "Quest" - now you can change the values of your created quest to whatever you need. The item field refers to the quest reward. This can be left blank if no reward is to be given to the player, otherwise you'll need to drag the item scriptable object into the field. The QuestNPC script should be placed on NPCs in the game that will have dialogue and quests to give to the player. The Quest script is used for scriptable object quests. The QuestManager script handles cycling through quests, as well as the displaying of quests in the UI. 

![image](https://github.com/ID274/com.id274.adventuregametoolkit/assets/158279241/35f68a39-91c0-4f68-8526-9711537b10f8)

![image](https://github.com/ID274/com.id274.adventuregametoolkit/assets/158279241/b7baf6b8-c0b7-4bc6-ab74-ea9fc114bd60)

![image](https://github.com/ID274/com.id274.adventuregametoolkit/assets/158279241/5cadd9d4-9bc5-4ede-ab44-c0969e121a02)

Corresponding Scripts:
* QuestNPC.cs
* Quest.cs
* QuestManager.cs



**Map Generation System**

The map generation system creates a random tilemap based on set values in the inspector at runtime. This is not included in the sample scene as it is a completely optional system. It uses values mapHeight and mapWidth, as well as the boolean spawnPlants to determine the dimensions, as well as whether to spawn trees and bushes. You can also add ground/water tiles by assigning them in the "Prefabs" section in the inspector. All objects in the prefabs section have the same chance of spawning, so you can alter the tilemap's chances of spawning for example water tiles to be higher, by assigning it multiple times in the array. This system relies on the MapMesh script, which will generate a navmesh at runtime to allow proper obstacles and navigation for the player. The PlantScript is in charge of handling the plants spawning, but is completely optional.

![MicrosoftTeams-image](https://github.com/ID274/com.id274.adventuregametoolkit/assets/158279241/d88808ea-e1fb-485b-9bb3-defddbb22bf7)

![image](https://github.com/ID274/com.id274.adventuregametoolkit/assets/158279241/09f889fa-3fbc-4e4e-a96a-a3cd77dd8c13)


Corresponding Scripts:
* MapGenerator.cs
* MapMesh.cs
* PlantScript.cs



**Player Controls**

The toolkit features point and click controls by using NavMesh. This allows for automatic obstacle detection and avoidance. The player will move to wherever the player clicks with the left mouse button, as long as there is a NavMesh there and a path to get there. It will avoid obstacles like trees and water, and will not walk off the map. The movement is disabled if the player is engaging in dialogue with an NPC, but other menus can be assigned in the inspector to work the same - the inspector will check if they are enabled in the hierarchy, and if they are, disable the point and click movement.

![image](https://github.com/ID274/com.id274.adventuregametoolkit/assets/158279241/795cc7b3-a1be-4628-ab8e-fde38790aad1)

Corresponding Scripts:
* PlayerMovement.cs

