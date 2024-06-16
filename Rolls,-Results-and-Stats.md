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

The `rollResults` option is a group that supports any number of subgroups for various result ranges. This system includes special color-coding for `failure`, `partial`, `success`, and `critical` result ranges, but you can define any number of result ranges that you need. A future version of the system will include an additional setting for custom color-coding.

```toml
[rollResults.key]
  range = "6-"
  label = "Label to Display"
```

Here's what the parts in that format do:

* `key` - Each group is defined as `[rollResults.key]`, where `key` is a machine-safe version of your group name. Keys should contain letters, numbers, and hyphens only. For example, if your group was for "Partial Success", you could use the key `partial` or `partial-success`
* `range` - The `range` option lets you specify the dice rolls that should trigger this result. This supports the following notations:
  * `N-` - You can enter a range such as "6-" to handle all results equal or less than the number in the range.
  * `N+` - You can enter a range such as "10+" to handle all results equal or greater than the number in the range.
  * `N1-N2` - You can enter a range such as "7-9" to handle all results within that range, such as 7, 8, and 9.
  * `false` - If you want to temporarily disable a range without deleting it entirely or commenting it out, you can set the range to `false` to disable it.
* `label` - The label that's display in chat messages and on the **Move** form when creating new move items.

### Example rollResults

Here's an example of how to configure roll results for standard ranges in most PbtA games, which includes a 4th range for critical successes. To remove critical success, you could delete the 4th option and change the 3rd range to "10+" instead.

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

# Optional Fields
## Roll Shifting
Moves in the chat will display two buttons to alter their rolls, increasing or decreasing the roll's result by 1.

```toml
rollShifting = true
```

## Minimum/Maximum Modifier
If either option is included, roll modifiers will be capped to the input values. For example, if the minMod is set to -1 and the maxMod is set to +3, a roll that's 2d6-3 would be treated as 2d6-1 and a roll that's 2d6+5 would be treated as 2d6+3.

These fields don't depend on each other, there can be a game with a minimum modifier without a maximum, and vice versa.

```toml
minMod = -2
maxMod = 4
```

### Stat Clocks
Adds a number of pips to stats. It is useful for games such as Apocalypse World: Burned Over.

```toml
statClock = 4
```

### Stat Shifting
The Stat Shifting feature adds a new block at the end of the stats list that increases/decreases stats. It is useful for games such as Masks.

```toml
# Short Syntax
statShifting = true

# Long Syntax
[statShifting]
  # Everything is optional. Values shown are the defaults for English localization
  label = "Stat Shift" # String shown on Character Sheet. Otherwise localize "{stat} Shift"
  value = 1 # The value to be shifted up/down
  stat = "Stat" # String used to localize the label
  stats = "Stats" # String used to localize "Character shifts {stats}" on Chat Message
```

### Stat Toggle
The Stat Toggle will show up in each stat on character sheets. It is useful for games such as Apocalypse World (Highlights) and Dungeon World (Debilities). It can be input as either a single value field or as a group with `label` and `modifier` properties.

If a modifier is included, any toggled stats will have its rolls modified by that value, such as a penalty for Debilities. Otherwise, the modifier is 0. It is also possible to set the modifier to `adv` or `dis` to have the stat rolls be rolled with advantage/disadvantage [TODO add link]

```toml
# Short Syntax
# Sets the stat to 0.
statToggle = "Highlight"

# Long Syntax
# Configure stat toggle label and formula modifier.
[statToggle]
  label = "Debility"
  modifier = "-1"

# Special Syntax
# Sets the stat to roll with disadvantage
[statToggle]
  label = "Disadvantage"
  modifier = "dis"
```

### Stat Token
Defines a pool of tokens used for rolls made with that stat.

```toml
# Short Syntax (Boolean)
# Minimum = 0, Default = 0, Maximum = 1
statToken = true

# Short Syntax 2 (Number)
# Minimum = 0, Default = 0, Maximum = 5
statToken = 5

# Long Syntax
[statToken]
  default = 0
  min = 0
  max = 5
```

You can change the "Token" stat's name by creating a new stat with the name you want. You can read more about Character Stats on [TODO link]

```toml
[character.stats]
  token = "Luck Token"
```