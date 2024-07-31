# Actor Types
## Characters
Characters are actors meant to be used by players. They are defined under the `[character]` group in your sheet configuration.

## NPCs
NPCs are actors meant to be used by GMs. NPCs are defined under the `[npc]` group in your sheet configuration. 

## Custom Actors
You can define multiple custom actor types. You use the same structure as a Character or NPC, but you use your custom actor type name instead of `character` or `npc` in all of your properties. The default name is `[other]`, but it can be anything.

Any TOML config that isn't defined ***will*** be considered a custom actor.

# Required Fields
## Stats
>[!Note]
> Stats are not required for NPCs.

Defines the stats used by your player characters. Each stat is written as direct assignment with the short syntax, such as the following:

```
[character.stats]
  cool = "Cool"
  hard = "Hard"
  hot = "Hot"
  sharp = "Sharp"
  weird = "Weird"
```

> [!Warning]
> **Reserved Terms:** You can't have a stat with a key (name at the left) set as `ask`, `formula` or `prompt`. These keys are used internally by the system.  
> If you have Stat Tokens enabled, a stat with a key set as `token` will have special behavior.

## Attributes
Attributes are used in the PbtA system to track things that are not stats or moves. For instance, **Harm** in _Apocalypse World_, **Look** in _Dungeon World_, and **Conditions** in _Masks_ would all be considered attributes when making a sheet in the PbtA system.

Attributes have a `position` property that is used to define where in the sheet they will be displayed. You can omit this property to have an attribute to not be displayed.
This system supports only two positions:
- `left`, a column to the left of the Moves section.
- `top`, at the top of the sheet, directly below Stats.

<details>
<summary>Example</summary>

```toml
[character.attributes.armor]
  type = "Number"
  label = "Armor"
  position = "top"
[character.attributes.harm]
  type = "Clock"
  max = 6
  default = 0
  position = "top"
[character.attributes.damage]
  type = "Roll"
  label = "Damage"
  default = "1d10"
  position = "top"
[character.attributes.look]
  type = "LongText"
  label = "Look"
  position = "left"
[character.attributes.weight]
  type = "Resource"
  label = "Weight"
  position = "left"
[character.attributes.conditions]
  type = "ListMany"
  label = "Conditions"
  description = "Choose all that apply:"
  condition = true
  options = [
    "Afraid (-2 to engage)",
    "Angry (-2 to comfort)",
    "Guilty (-2 to provoke)",
    "Hopeless (-2 to unleash)",
    "Insecure (-2 to defend)"
  ]
  position = "left"
```

</details>

### Playbook Specific Attributes
You can set an attribute to be displayed only if an actor has the chosen playbook. It accepts either the Playbook's name or its slug.

```toml
[character.attributes.foo]
  type = "Clock"
  label = "Foo"
  position = "top"
  playbook = "The Chosen" # or "the-chosen"
```

### Limited Visibility of Attributes
You can set an attribute to not be displayed to users that have limited ownership of a playbook.

```toml
[character.attributes.foo]
  type = "Clock"
  label = "Foo"
  position = "top"
  limited = true
```

### Attribute Types

For a full list of attribute types and how to use them, see the [Attribute Types page](https://github.com/asacolips-projects/pbta/wiki/Attribute-Types). Here is a list of the available attribute types.

<details>
<summary>Available Attribute Types</summary>

* **Number** - Attributes that should be numeric values only.
* **Text** - Plain text values in a single-line text field.
* **LongText** - Plain text values in a text area that spans multiple lines. In a future version of the system, this will support the TinyMCE text editor.
* **Resource** - Numeric value fields that support both a current `value` and `max` value.
* **Clock** - Numeric value fields with current and max values, but the front-end widget will be a series of checkboxes.
* **Xp** - Numeric value fields with current and max values, but the front-end widget will be a series of radio circles. In a future version of the system, this will support additional values to better tie it to character advancement.
* **Checkbox** - A single checkbox with a label.
* **ListMany** - Multiple checkboxes with labels that can support any number of them being checked at a given time. In a future version of the system, there will be a "limit" option to specify how many options can be chosen by characters at once. In addition, ListMany can be used to handle conditions if the labels of your options include a number (such as -2) and the `condition = true` property is included in the attribute.
* **Roll** - A text field along with a button to trigger dice rolls based on its current value. Works best with a supplied `default` value, such as `default = "d10"`

</details>

## Move Types
Defines the move types that can be used to organize moves in a character's sheet.

A move type can be created as a group to have one of the following properties:
- `creation`, which adds the move types to the actor when it is created.
- `playbook`, which adds a field to the Move's sheet to set the playbook that move is from. This is purely visual.

```toml
# Short Syntax
[character.moveTypes]
  basic = "Basic Moves"
  advanced = "Advanced Moves"
  class = "Class Moves"

# Long Syntax
[character.moveTypes.basic]
  label = "Basic Moves"
  creation = true
[character.moveTypes.advanced]
  label = "Advanced Moves"
[character.moveTypes.class]
  label = "Class Moves"
  playbook = true
```

## Equipment Types
Defines the equipment types that can be used to organize equipment in a character's sheet.

```toml
[character.equipmentTypes]
  gear = "Gear"
  loot = "Loot"
```

# Optional Fields
## Base Type
> [!Note]
> This field is only available to Custom Actor Types.

You can choose whether the custom actor will behave like a Character's (support for Stats) or a NPC's.

If a base type isn't set, the actor sheet will be rendered as a Character. Effectively, this configuration is only important to set NPC-like actors.


```toml
[other]
  label = "Custom Actor Type"
  baseType = "npc"
```

## Description
Adds new description editors to the Description tab. Descriptions can also have the `limited` and `playbook` properties, similar to Attributes.

If no descriptions are set, a default `biography` description will be set.

```toml
[character.description.foo]
  label = "Foo"
  value = "Lorem ipsum"
```

## Label
Replaces the Character/NPC names on places such as the Character Creation dialog. Labels are localized when the TOML is parsed.

```toml
[character]
  label = "Protagonist"
```