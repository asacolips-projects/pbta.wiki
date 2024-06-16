# TOML
## What is TOML?
TOML is [Tom's Obvious, Minimal Language](https://github.com/toml-lang/toml) and is very similar to working with an INI file. This system uses it due to how much easier it is to read than JSON while not having strict indentation or spacing rules.

## Basic Syntax

The basic syntax of TOML for the sheet configuration uses the following structure:

* `# Comment` - Turn any line into a comment that gets ignored by prefixing it with #
* `variable = "value"` - Any variable can be assigned a value by setting it equal to some value. Numbers  or true/false can be written directly, while text/strings should be in " quotation marks. Variable names should be machine-safe (letters, numbers, and hyphens only). The following types of values are supported:
  * **String:** `"value"` - Any text value enclosed in `"` marks. This is the most common type used in sheet configuration, and will also work for numbers. When in doubt, enter your value as a string surrounded by quotation marks.
  * **Number:** `0` - Numeric values can be entered without `"` marks.
  * **Boolean:** `true` - Boolean values can be entered as either `true` or `false`. Most commonly used for default values on checkbox attributes.
  * **Array:** `["Apple", "Orange", "Banana"]` - Arrays of values, such as options for checkboxes. Arrays are a bit more advanced and will be covered later in the **Character Sheets** section.
  * **Subgroup:** Rather than having a value assigned directly, an option can be set as a subgroup, following the rules for writing groups listed below. More details and examples of groups and subgroups will be shown in the **Character Sheets** section.
* `[group]` - Groups can be defined with `[` and `]` around the group name. Groups can also be nested. Indentation of group children is not required, but is recommended for legibility. Nested groups need to include the parent group's prefix and a period, such as `[group.subgroup]`. Sub groups should be machine-safe (similar to variable names).

# Complete Example
# A Complete Example

Based on the previous sections, here's a complete example of a sheet configuration for the PbtA system.

```toml
# Configure Rolls
rollFormula = "2d6"
statToggle = "Toggle"

# Define roll result ranges.
[rollResults]
  [rollResults.failure]
    range = "6-"
    label = "Complications..."
  [rollResults.partial]
    range = "7-9"
    label = "Partial success"
  [rollResults.success]
    range = "10+"
    label = "Success!"

########################################
## CHARACTERS ##########################
########################################
# Define the character group.
[character] # Note: this isn't required.

  # Define stats.
  [character.stats]
    foo = "Foo"
    bar = "Bar"
    bas = "Bas"

  # Define attributes.
  [character.attributes] # Note this isn't required
    [character.attributes.harm]
      type = "Clock"
      label = "Harm"
      max = 6
      position = "top"
    [character.attributes.armor]
      type = "Number"
      label = "Armor"
      position = "top"
    [character.attributes.hold]
      type = "Resource"
      label = "Hold"
      position = "top"
    [character.attributes.xp]
      type = "Xp"
      label = "Xp"
      max = 5
      position = "top"

    # Define sidebar details.
    [character.attributes.harmConditions]
      type = "ListMany"
      label = "Conditions"
      options = [
        "Unconscious",
        "Blinded",
        "Deafened",
        "Paralyzed",
        "Stunned",
        "Weakened",
        "Dying",
      ]
      position = "left"
    [character.attributes.look]
      type = "LongText"
      label = "Look"
      position = "left"

  # Define groups for moves.
  [character.moveTypes]
    basic = "Basic Moves"
    peripheral = "Advanced Moves"
    class = "Class Moves"

  # Define groups for equipment.
  [character.equipmentTypes]
    gear = "Gear"
    loot = "Loot"

########################################
## NPCS ################################
########################################
# Define stats.
[npc]
  # Define attributes.
  [npc.attributes] # Note this isn't required
    [npc.attributes.harm]
      type = "Resource"
      label = "Harm"
      position = "top"
    [npc.attributes.damage]
      type = "Roll"
      label = "Damage"
      default = "d6"
      position = "top"
    [npc.attributes.loot]
      type = "Text"
      label = "Loot"
      position = "top"
    [npc.attributes.look]
      type = "LongText"
      label = "Look"
      position = "left"
    [npc.attributes.drive]
      type = "LongText"
      label = "Drive"
      position = "left"

  # Define logical groups for moves.
  [npc.moveTypes]
    gm = "GM Moves"

  # Define logical groups for moves.
  [npc.equipmentTypes]
    loot = "Loot"
```
