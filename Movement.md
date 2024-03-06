# Overview

The players and the NPC's have set coordinates they'd need to move towards. We save the coordinates beforehand by using the [Enum extensions](https://github.com/Team-Swamp/IceBites/wiki/Enum-extensions). This allows us to save the Player's possible destinations and the NPC's possible destinations.



Written by : William



# Usage

| Methods                      | Return        | Description                                                                                                       |
|:----------------------------:|:-------------:|:-----------------------------------------------------------------------------------------------------------------:|
| `MoveTowardsGridPoint(Enum)` | `Ienumerator` | This moves the object (Player or NPC) towards a given coordinate from the Enum that is assigned to it's parameter |
| `StartMoving(Enum)`          | `Void`        | This starts the coroutine that moves the player. In here we assign the enum which contains the coordinates.       

To add:
* [Player movement](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Player/Movement/PlayerMovement.cs)
* [NPC movement](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/NPC/NpcMovement.cs)
* Gif of movement

# Source