> [!Note]
> Despite being related to actors, all of these fields are meant to be added outside the scope of an actor, just like you'd do for Rolls and Results.

# Optional Fields
## Stat Clocks
Adds a number of pips to stats. It is useful for games such as Apocalypse World: Burned Over.

```toml
statClock = 4
```

## Stat Shifting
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

## Stat Toggle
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

## Stat Token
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