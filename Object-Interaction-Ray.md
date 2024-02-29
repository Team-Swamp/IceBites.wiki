# Overview

The Object Interaction Ray to be able to interact with objects with a specific interactable tag.

# Usage

| Methods | Return | Description |
| ---------|----------|----------|
| - `GetMousePosition` | `Vector3` | Gets the position of the mouse / finger on the touchscreen |
| - `Interact` | `void` | Shoots out a raycast in the direction of GetMousePosition, that when it hits an object with the INTERACTABLE_TAG invokes an event |

| Events | Description |
| ---------|----------|
| `onInteract` | The event that triggers when the ray from Interact collides with this object. |

<details>
  <summary>Interaction Ray Code</summary>
  
  ![image](https://github.com/Team-Swamp/Project-VooDoo/assets/70641223/3d4f2ec0-70c8-45e2-a19b-dca3eeae7516)
</details>

# Source

* [Interaction Ray (Input Parser)](https://github.com/Team-Swamp/Project-VooDoo/blob/develop/Assets/Scripts/Player/Input%20Parser/InputParser.cs)
* [Interactable Object](https://github.com/Team-Swamp/Project-VooDoo/blob/develop/Assets/Scripts/Framework/InteractableObject.cs)