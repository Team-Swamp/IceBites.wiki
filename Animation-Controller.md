# Overview

The animation controller is a simple script that controls the animations of either the player or the NPC. This works by creating triggers that will decide wether an animation gets played.

Written by - William

# Usage
The script requires a component of the type Animator. Otherwise it will not function properly

| `Methods` | `Return` | `Description` |
| --- | --- | --- |
| +`PlayAnimation(string animation)` | `Void` | Play's an animation by activating the trigger given as a string |
| -`IsValidAnimation(string animationName)` | `Bool` | Checks if the animation trigger exists. |

# Source

If u wish to take a closer look at the script

[Animation Controller](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Animation/AnimationController.cs)