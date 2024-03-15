Two crucial systems are integral to the game's functionality. Firstly, the [Object Interaction Ray](#object-interaction-ray) was meticulously crafted to ensure universal interactability across all devices, allowing players to seamlessly click and engage with various elements within the game world. Secondly, the [Cooking System](#cooking-system) stands as the cornerstone of gameplay mechanics; without it, the immersive experience would be sorely lacking.

## Object Interaction Ray
The Object Interaction Ray is a versatile tool designed to enhance gameplay across various platforms, including PC, mobile, and tablet devices. With its universal functionality, players can seamlessly click and interact with in-game elements, ensuring a smooth and immersive gaming experience regardless of the device they're using. This intuitive feature adds depth and engagement to gameplay, allowing users to effortlessly navigate and engage with the virtual world at their fingertips.

![InteractRaygif](https://github.com/Team-Swamp/IceBites/assets/70641223/2c7f4aac-3282-4ef1-930b-981683a2d5b6)

The Object Interaction Ray empowers players to freely navigate and explore the kitchen environment within the game. With this feature, players can seamlessly move around the virtual space, grab ingredients, and use appliances with ease.

![RayInResturant](https://github.com/Team-Swamp/IceBites/assets/70578065/6f2ca294-2a65-434c-9816-59854fa22acc)

## Cooking System
Cooking takes center stage in the game, offering players a hands-on experience where they can handle ingredients, cook fish, and combine elements to create various dishes. The main gameplay revolves around preparing these dishes to serve to customers. Below, you'll find a simple flowchart guiding you through the steps of making each dish. Enjoy the process of culinary creation as you dive into the world of cooking and cater to the tastes of your virtual clientele.

<details>
  <summary>In game cooking image</summary>
 
  ![image](https://github.com/Team-Swamp/IceBites/assets/70578065/3cd150ef-4a51-487b-a3ea-a3721b3d4eb7)
</details>

```mermaid
---
title: Dishes flowchart.
---
flowchart TD
    Sushi([Sushi])
    FT([Fish taco])
    FB([Fish burger])
    IC([Iced coffee])
    IT([Iced tea])
    IW([Iced water])
    FS([Fish smoothie])
    C([Cupcake])

    Blender-->FS
    Coffee-machine-->IC;
    Coffee-machine-->IT;
    Coffee-machine-->IW;
    Display-window-->C;
    Cooked-fish-->FB;
    Get-ingredient-from-basket-->Raw-fish;
    Raw-fish-->|Grill|Cooked-fish;
    Get-ingredient-from-basket-->Bread;
    Bread-->FB;
    Get-ingredient-from-basket-->Tacoshell;
    Tacoshell-->FT;
    Cooked-fish-->FT;
    Get-ingredient-from-basket-->Seaweed;
    Raw-fish-->Sushi;
    Seaweed-->Sushi;
```