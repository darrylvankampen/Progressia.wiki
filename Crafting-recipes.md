# Crafting Recipes

Crafting recipes define **what** a player can craft, **which materials** are required, **how long** crafting takes, and **what the results** are.  
Recipes are consumed by the `CraftingEngine` and are fully data-driven.

This page documents the structure and meaning of a crafting recipe JSON file.

----------

## Basic Example

```
{
    "id": "cook_swordfish",
    "name": "Cook Swordfish",
    "icon": "/icons/items/food/cooked_swordfish.png",
    "category": "cooking",
    "time": 3200,
    "inputs": [
        {
            "item": "raw_swordfish",
            "amount": 1
        }
    ],
    "outputs": [
        {
            "item": "cooked_swordfish",
            "amount": 1
        }
    ],
    "failOutputs": [
        {
            "item": "burned_food",
            "amount": 1
        }
    ],
    "xp": 21,
    "skill": "cooking",
    "requiredLevel": 50,
    "cancelPolicy": "partial"
}
``` 

----------

## Field Reference

### `id` (string, required)

Unique identifier for the recipe.

-   Must be **globally unique**
    
-   Used by the crafting queue, save state, and engine logic
    

`"id":  "cook_swordfish"` 

----------

### `name` (string, required)

Display name used in the UI, notifications, and logs.

`"name":  "Cook Swordfish"` 

----------

### `icon` (string, optional)

Path to the icon representing the crafted item.

`"icon":  "/icons/items/food/cooked_swordfish.png"` 

----------

### `category` (string, optional)

Logical grouping used for UI filtering and organization.

Common examples:

-   `"cooking"`
    
-   `"smithing"`
    
-   `"crafting"`
    
-   `"fletching"`
    

`"category":  "cooking"` 

----------

### `time` (number, required)

Base crafting time **per item**, in milliseconds.

-   Multiplied by the craft quantity
    
-   Modified by skill speed bonuses (`getFinalStats()`)
    

`"time":  3200` 

----------

## Inputs & Outputs

### `inputs` (array, required)

Items required to start crafting the recipe.

`"inputs":  [  {  "item":  "raw_swordfish",  "amount":  1  }  ]` 

-   Inputs are **reserved at craft start**
    
-   On cancel, refunds depend on `cancelPolicy`
    

----------

### `outputs` (array, required)

Items produced on a **successful** craft.

`"outputs":  [  {  "item":  "cooked_swordfish",  "amount":  1  }  ]` 

-   Multiplied by the number of successful items
    

----------

### `failOutputs` (array, optional)

Items produced on a **failed** craft (e.g. burned food).

`"failOutputs":  [  {  "item":  "burned_food",  "amount":  1  }  ]` 

-   Only used if the recipe supports failure mechanics
    
-   Evaluated **per item**, not per batch
    

----------

## Skill & Progression

### `skill` (string, required)

The skill associated with this recipe.

`"skill":  "cooking"` 

Used for:

-   Level checks
    
-   XP calculation
    
-   Speed and XP modifiers
    

----------

### `requiredLevel` (number, required)

Minimum skill level required to craft the recipe.

`"requiredLevel":  50` 

If the player does not meet this requirement:

-   The recipe may still be visible in the UI
    
-   Crafting is not allowed
    

----------

### `xp` (number, required)

Base XP awarded **per successful item**.

`"xp":  21` 

-   Multiplied by quantity
    
-   Modified by XP bonuses from `getFinalStats()`
    
-   Failed items may grant reduced XP (engine-defined)
    

----------

## Cancel Behavior

### `cancelPolicy` (string, optional)

Defines what happens when an active craft is cancelled.

Possible values:
`"none"` No refund (default)
`"partial"` Partial refund based on progress
`"full"` Full refund if the craft is cancelled before completion

`"cancelPolicy":  "partial"` 

**Partial refund example:**

-   40% progress → ~60% of reserved inputs refunded
    
-   Amounts are rounded down per item


***

## Summary

A crafting recipe defines:

-   **What** is crafted (`outputs`)
    
-   **What it costs** (`inputs`)
    
-   **How long it takes** (`time`)
    
-   **Who can craft it** (`skill`, `requiredLevel`)
    
-   **What can go wrong** (`failOutputs`)
    
-   **What happens on cancel** (`cancelPolicy`)
    

Because recipes are fully data-driven, new content can be added without modifying the `CraftingEngine`.