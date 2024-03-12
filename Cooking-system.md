# Overview
I'm cooking with code and game objects.

# Usage

```mermaid
---
title: Cooking
---
classDiagram
    HeldItem --|> IngriedientObject 
    HeldItem --|> DishManager 

    class HeldItem{
        

    }
    class IngriedientObject{
        
    }
    class DishManager{
        
    }
    
```
```mermaid
---
title: Make a dish.
---
flowchart TD
    Sushi([Sushi])
    FT([Fish taco])
    FB([Fish burger])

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

# Source