# Overview
The Object Interaction Ray is a versatile tool designed to enhance gameplay across various platforms, including PC, mobile, and tablet devices. With its universal functionality, players can seamlessly click and interact with in-game elements, ensuring a smooth and immersive gaming experience regardless of the device they're using. This intuitive feature adds depth and engagement to gameplay, allowing users to effortlessly navigate and engage with the virtual world at their fingertips.

> Also on the [Technical Design page](https://github.com/Team-Swamp/IceBites/wiki/Technical-Design#object-interaction-ray).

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