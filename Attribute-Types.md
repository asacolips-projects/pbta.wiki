The PbtA system supports several attribute types. Each attribute type has a required **type** property

## Optional Properties
All attribute types support the following common properties, which are optional:

* **label** - The label placed above the input on the character sheet.
* **description** - Descriptive text below the label and above the input.
* **default** - The default value of the attribute.
* **customLabel** - If set to `true`, this will turn the label for the attribute into a text field that can be overridden on each character sheet.
* **playbook** - Sets if the attribute is playbook-specific. Read more about it on the [Playbooks page](https://github.com/asacolips-projects/pbta/wiki/Playbooks#attributes).
* **position** - The position where the attribute will be displayed on a sheet. Valid values: `"top"`, `"left"`, or omit to hide the attribute from the sheet.
* **limited** - If set to `true`, this attribute will not be visible to users with limited ownership of the actor.

## Short Syntax

Some attributes can alternatively be written using a short syntax format by only specifying the type and allowing the label to be inferred from the option name. If attributes have required properties, such as the `max` property on `Clock` attributes, they cannot be entered using the short syntax.

```toml
armor = "Number"
harm = "Clock"
```

## Number
Basic number input.

<img width="190" alt="Number" src="https://github.com/user-attachments/assets/17622883-bd08-4eb6-aa45-c31bb93f3291" />

```toml
[character.attributes.armor]
  type = "Number"
  default = 0
  position = "top"
```

## Text

Basic text input.

<img width="195" alt="Text" src="https://github.com/user-attachments/assets/22a1b156-cc3a-47cd-9901-60abc59c1287" />

```toml
[character.attributes.nickname]
  type = "Text"
  position = "left"
```

## LongText

Text area field, used for larger text descriptions.

<img width="198" alt="LongText" src="https://github.com/user-attachments/assets/116a46f4-30ff-41e4-82b9-0338b2015720" />

```toml
[character.attributes.look]
  type = "LongText"
  position = "left"
```

## Resource

Numeric resource with both current and max values.

<img width="187" alt="Resource" src="https://github.com/user-attachments/assets/93f2f6c6-2d70-4cd7-aa72-7f556f82cd4d" />

```toml
[character.attributes.mana]
  type = "Resource"
  label = "Mana"
  max = 4
  default = 4
  position = "top"
```

## Clock/XP

Numeric resource that uses checkboxes to determine the current amount (like **Harm** in _Apocalypse World_). Clocks and XP are completely similar, except for the fact Clocks have checkboxes (square) and XP have Radio buttons (circles).

<img width="190" alt="Clock" src="https://github.com/user-attachments/assets/83fb7021-f02d-42be-90f7-0a314a41f449" />
<img width="187" alt="Xp" src="https://github.com/user-attachments/assets/f4d75d8b-d372-40c9-baf9-0a38a6b7b68a" />


```toml
[character.attributes.harm]
  type = "Clock"
  label = "Harm"
  max = 6
  default = 0
  position = "top"
```

```toml
[character.attributes.improvement]
  type = "Xp"
  label = "Improvement"
  max = 7
  default = 0
  position = "top"
```

## Checkbox

Single checkbox with label. If using the "default" property on checkboxes, it should be entered as either "true" or "false" (no quote marks).

<img width="195" alt="Checkbox" src="https://github.com/user-attachments/assets/2363510d-a32c-4004-b828-353e45a40f0e" />

```toml
[character.attributes.wounded]
  type = "Checkbox"
  label = "Wounded"
  checkboxLabel = "Untreated wounds"
  default = false
  position = "top"
```

## Lists
There are two types of Lists on PbtA: `ListOne`, for single-choice inputs, and `ListMany`, for multiple-choice inputs.

### List Properties

**Sorting** Lists support have an optional `sort = true` property, which sorts list's options alphabetically. I suggest using this for any list that is already sorted alphabetically but uses localization, since the order can be different based on the language.

**Custom Labels** You can have an option to have a text input instead of a set label by setting its value to `[Text]`.

```toml
[character.attributes.list]
  # More configs
  options = [
    "[Text]"
  ]
```

**Multiple Checkboxes per Option** To enable multiple checkboxes for an option, add `|n` onto the end of the option.

```toml
[character.attributes.list]
  # More configs
  options = [
    "Afraid (-2 to engage)|3"
  ]
```

### Option Formats

Lists support multiple formats for defining options:

#### Array Format
```toml
options = ["Option 1", "Option 2", "Option 3"]
```

#### Object Format
```toml
[character.attributes.background.options]
  soldier = "Soldier"
  scholar = "Scholar"
  merchant = "Merchant"
```

#### Advanced Object Format
```toml
[character.attributes.conditions.options]
  [character.attributes.conditions.options.afraid]
    label = "Afraid"
    tooltip = "You take -2 ongoing to engage a threat"
```

#### Separator Syntax
Create multiple instances of the same option:
```toml
[character.attributes.wounds.options]
  wounds = "Wounds | 3"     # Creates 3 separate "Wounds" checkboxes
```

### ListOne
Multiple radio buttons with labels.

```toml
[character.attributes.status]
  type = "ListOne"
  label = "Status"
  description = "Character's current status"
  default = 2 # values are numeric, starting with 0 as the first option
  sort = false # Optional: sort options alphabetically
  options = [
    "Healthy",
    "Wounded",
    "Near Death",
    "Unconscious",
    "Dying"
  ]
  position = "left"
```

#### ListOne with Object Format
```toml
[character.attributes.background]
  type = "ListOne"
  label = "Background"
  default = "soldier"  # Use key name for object format
  
  [character.attributes.background.options]
    soldier = "Soldier"
    scholar = "Scholar"
    merchant = "Merchant"
```

### ListMany

Multiple checkboxes with labels.

> [!Warning]
> ListMany does not support the `default` property.

```toml
[character.attributes.gear]
  type = "ListMany"
  label = "Starting Gear"
  description = "Choose your starting equipment:"
  sort = true # Optional: sort options alphabetically
  options = [
    "Sword",
    "Shield", 
    "Leather Armor",
    "Backpack",
    "Rope (50 feet)"
  ]
  position = "left"
```

#### Conditions
ListMany attributes can also be used as conditions. If you set `condition = true` in your attribute, any numeric modifiers in the condition labels will be available as modifiers during move rolls.

```toml
[character.attributes.conditions]
  type = "ListMany"
  label = "Conditions"
  description = "Choose all that apply:"
  condition = true
  sort = false # Don't sort conditions - order matters
  options = [
    "Afraid (-2 to engage)",
    "Angry (-2 to comfort)",
    "Guilty (-2 to provoke)",
    "Hopeless (-2 to unleash)",
    "Insecure (-2 to defend)|3",
    "[Text]",
    "[Text]|4"
  ]
  position = "left"
```

#### Playbook Integration
```toml
[character.attributes.improvements]
  type = "ListMany"
  label = "Improvements"
  playbook = "fighter"      # Get options from playbook
  position = "left"
```

## Roll

A single text field and a roll button to make a dice roll based on its value.

```toml
[character.attributes.damage]
  type = "Roll"
  label = "Damage"
  default = "d10"
  showResults = true    # Optional: show roll results (default: true)
  position = "left"
```

### Roll Properties

* **showResults** - Optional boolean (default: `true`). When `false`, hides the roll results from being displayed.
