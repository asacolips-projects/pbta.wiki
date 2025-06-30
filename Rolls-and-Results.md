![image (8)](https://github.com/asacolips-projects/pbta/assets/5288872/31835b80-2904-4c85-b82e-0f65c30600b9)

# Required Fields
## Roll Formula
Sets the default dice roll formula used for all move and stat rolls made by characters when a specific dice roll formula isn't provided. Rolls should be input as Strings (e.g. `"2d6"`, `"2d10"`, or `"d8+d6"`).

When a NPC makes a roll, it is typically with a custom formula that's written out fully in the move and ignores this setting.

```toml
rollFormula = "2d6"
```

## Roll Results
Sets the result ranges used for moves and stat rolls. Each range should be a subgroup with `range` and `label` properties.

The `rollResults` option is a group that supports any number of subgroups for various result ranges. This system includes special color-coding for `failure`, `partial`, `success`, and `critical` result ranges, but you can define any number of result ranges that you need.

```toml
[rollResults]
  [rollResults.failure]
    range = "6-"
    label = "Complications..."
  [rollResults.partial]
    range = "7-9"
    label = "Partial success"
  [rollResults.success]
    range = "10-12"
    label = "Success!"
  [rollResults.critical]
    range = "13+"
    label = "Critical Success!"
```

Here's what the parts in that format do:

* `key` - Each group is defined as `[rollResults.key]`, where `key` is a machine-safe version of your group name. Keys should contain letters, numbers, and hyphens only. For example, if your group was for "Partial Success", you could use the key `partial` or `partial-success`
* `range` - The `range` option lets you specify the dice rolls that should trigger this result. This supports the following notations:
  * `N-` - You can enter a range such as "6-" to handle all results equal or less than the number in the range.
  * `N+` - You can enter a range such as "10+" to handle all results equal or greater than the number in the range.
  * `N1-N2` - You can enter a range such as "7-9" to handle all results within that range, such as 7, 8, and 9.
  * `false` - To disable a range without deleting it entirely or commenting it out.
* `label` - The label that is displayed in chat messages and on the **Move** form when creating new move items.


# Optional Fields

## Minimum/Maximum Modifier
If either option is included, roll modifiers will be capped to the input values. For example, if the minMod is set to -1 and the maxMod is set to +3, a roll that's 2d6-3 would be treated as 2d6-1 and a roll that's 2d6+5 would be treated as 2d6+3.

These fields don't depend on each other, there can be a game with a minimum modifier without a maximum, and vice versa.

```toml
minMod = -2
maxMod = 4
```

## Roll Shifting
Moves in the chat will display two buttons to alter their rolls, increasing or decreasing the roll's result by 1.

```toml
rollShifting = true
```


## Skip Attribute Grant
Prevents automatic granting of playbook attributes during character creation. Useful for modules that handle attribute granting differently.

```toml
skipAttributeGrant = false
```

# Advanced Roll Formula Examples

The `rollFormula` field supports various dice notations beyond the standard `"2d6"`:

## Standard PbtA Systems
```toml
rollFormula = "2d6"     # Apocalypse World, Dungeon World, etc.
rollFormula = "2d10"    # Some modern PbtA variants
rollFormula = "3d6"     # Bell curve distribution
rollFormula = "1d20"    # For PbtA games adapted to d20 mechanics
```

## Mixed Dice Systems
```toml
rollFormula = "d6+d8"   # Mixed dice (6-sided + 8-sided)
rollFormula = "d8+d6"   # Order doesn't matter for mixed dice
```

# Advanced Roll Results Configuration

## Multiple Result Ranges
You can define as many result ranges as needed for your game:

```toml
[rollResults]
  [rollResults.failure]
    range = "6-"
    label = "Miss..."
  [rollResults.partial]
    range = "7-9"
    label = "Partial Success"
  [rollResults.success]
    range = "10-11"
    label = "Success!"
  [rollResults.critical]
    range = "12+"
    label = "Critical Success!"
```

## Color-Coded Result Types
The system provides special color-coding for these result keys:
* `failure` - Red styling
* `partial` - Yellow styling  
* `success` - Green styling
* `critical` - Blue styling

Custom result keys will use default styling.

# Roll Range Formats

The `range` property supports several formats:

## Lower Bound (N or less)
```toml
range = "6-"     # 6 or lower
range = "3-"     # 3 or lower
```

## Upper Bound (N or higher)  
```toml
range = "10+"    # 10 or higher
range = "12+"    # 12 or higher
```

## Exact Range (N1 through N2)
```toml
range = "7-9"    # 7, 8, or 9
range = "10-12"  # 10, 11, or 12
range = "2-5"    # 2, 3, 4, or 5
```

## Single Number
```toml
range = "1"      # Exactly 1
range = "20"     # Exactly 20
```

# System Integration

## Chat Message Display
Roll results appear in chat messages with:
* Color-coded backgrounds based on result type
* Result label text
* Roll breakdown showing dice rolled + modifiers

## Move Integration
When creating Move items:
* Result ranges appear in dropdown menus
* Labels are used for move outcome descriptions
* Custom ranges are automatically included

## Token Integration
Result ranges work with:
* Character stat rolls
* NPC custom rolls
* Equipment-based rolls
* Condition modifiers
