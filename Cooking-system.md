# Overview
The main mechanic of the game is cooking. It's a system that lets you hold ingredients and dishes, cook some fish, and combine ingredients. Below is a [flowchart](#dishes-flowchart) of how to make every dish. This is the activity that the player engages in during gameplay: preparing dishes to serve to customers.

# Usage

## Dishes flowchart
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

## UML

```mermaid
---
title: Cooking
---
classDiagram
    class HeldItem {
        
    }
    class IngredientObjectEditor {
        - SerializedProperty _ingredient
        - SerializedProperty _cookedMat
        - SerializedProperty _onBeingPrepared
        - SerializedProperty _onCooked
        + OnInspectorGUI()
        - OnEnable()
    }
    class DishManager {
        - GameObject displayDish
        - List<IngredientObject> ingredients
        - UnityEvent onDishMade
        + AddIngredient(IngredientObject target)
        + CanMakeDish(IngredientObject target) : bool
        + SetDishPosition(Vector3 targetPos)
        - CanMakeDish(IngredientObject target) : (bool, GameObject)
        - MakeDish()
        - SetParent()
    }
    class InteractableObject {
        + UnityEvent onInteract
    }
    class IngredientBasket {
        - GameObject ingredient
        - ItemHolding player
        + GiveIngredient()
    }
    class IngredientObject {
        + DishManager parent
        - Ingredient ingredient
        - Material cookedMat
        - IngredientState _state
        + IngredientState() IngredientState - getter
        - UnityEvent onBeingPrepared
        - UnityEvent onCooked
        + ChangeState(int targetState)
        + ChangeState(IngredientState targetState)
        + CookFish(IngredientObject fish)
    }
    class KitchenAppliance {
        - const string NEW_DISH_NAME
        - bool useTimer
        - GameObject newDishGameObject
        - Transform ingredientPosition
        - ItemHolding player
        - DishManager dishManager
        - IngredientObject ingredientObject
        - Timer _timer
        - GameObject _dishGameObject
        - Awake()
        + SetOrPickUpItem()
        + SetIngredient()
        + RemoveIngredient()
        + ChangeCurrentIngredientState(int targetState)
        + ChangeCurrentIngredientState(IngredientState targetState)
        + CookFish()
        + GiveHeldItem()
        - Grill()
        - CreateDish()
        - FillDish(IngredientObject targetIngredient)
    }
    class RecipesHolder {
        - Recipe[] recipes
        +  Recipes() Recipe[] - getter
    }
    class Singleton {
        + get : T
        # Awake()
    }
    class Recipe {
        ScriptableObject:
        + Ingredient firstIngredient
        + Ingredient secondIngredient
        + GameObject dishModel
    }
    class ItemHolding {
        - Transform heldItemPosition
        - HeldItem currentItem
        + CurrentItem() HeldItem - get / set
        + SetHeldItem(HeldItem targetHeldItem)
        + CreateHeldItem(GameObject targetHeldItem)
    }
    class Ingredient-state{
        Enum:
        RAW,
        BEING_PREPARED,
        COOKED
    }
    class Ingredient-type{
        Enum:
        NONE,
        FISH_RAW,
        FISH_COOKED,
        BREAD,
        TACO_SHELL,
        SEAWEED
    }
    class Dish-type{
        Enum:
        SUSHI,
        FISH_SANDWICH,
        FISH_TACO,
        CUPCAKE,
        ICED_COFFEE,
        ICED_TEA,
        ICED WATER
    }

    HeldItem <|-- DishManager
    Recipe --> RecipesHolder
    HeldItem --> ItemHolding
    KitchenAppliance <--> ItemHolding
    IngredientBasket <--> ItemHolding
    RecipesHolder <-- IngredientObject
    HeldItem <|-- IngredientObject
    InteractableObject <|-- IngredientBasket
    IngredientObject --|> Ingredient-state
    IngredientObject --|> Ingredient-type
    Recipe --|> Ingredient-type
    DishManager--|> Dish-type
    InteractableObject <|-- KitchenAppliance
    Singleton <|-- RecipesHolder
    IngredientObjectEditor .. IngredientObject
```

# Source
## Ingredient
* [IngredientObject](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Cooking/IngredientObject.cs)
* [IngredientObjectEditor](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Editor/IngredientObjectEditor.cs)
* [Ingredient](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Enums/Ingredient.cs)
* [IngredientState](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Enums/IngredientState.cs)

## Dish
* [DishManager](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Cooking/DishManager.cs)
* [Dish](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Enums/Dish.cs)
* [Recipe](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/ScriptableObjects/Recipe.cs)
* [RecipesHolder](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Cooking/RecipesHolder.cs)

## Kitchen appliance
* [KitchenAppliance](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Cooking/KitchenAppliance.cs)
* [IngredientBasket](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Cooking/IngredientBasket.cs)

## Held item
* [HeldItem](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Cooking/HeldItem.cs)
* [ItemHolding](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Player/ItemHolding.cs)