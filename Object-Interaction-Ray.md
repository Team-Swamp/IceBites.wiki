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
  <summary>Interaction Ray Preview</summary>
 
  ![InteractRaygif](https://github.com/Team-Swamp/IceBites/assets/70641223/2c7f4aac-3282-4ef1-930b-981683a2d5b6)
</details>

# Source

* [Interaction Ray (Input Parser)](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Player/Input%20Parser/InputParser.cs)
* [Interactable Object](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/InteractableObject.cs)