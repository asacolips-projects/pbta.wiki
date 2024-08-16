The PbtA system supports several attribute types. Each attribute type has a required **type** property

## Optional Properties
All attribute types support the following common properties, which are optional:

* **label** - The label placed above the input on the character sheet.
* **description** - Descriptive text below the label and above the input.
* **default** - The default value of the attribute.
* **customLabel** - If set to `true`, this will turn the label for the attribute into a text field that can be overridden on each character sheet.
* **playbook** - Sets if the attribute is playbook-specific. Read more about it on the [Playbooks page](https://github.com/asacolips-projects/pbta/wiki/Playbooks#attributes).
* **position** - The position where the attribute will be displayed on a sheet.

## Short Syntax

Some attributes can alternatively be written using a short syntax format by only specifying the type and allowing the label to be inferred from the option name. If attributes have required properties, such as the `max` property on `Clock` attributes, they cannot be entered using the short syntax.

```toml
armor = "Number"
harm = "Clock"
```

## Number

Basic number input.

```toml
[character.attributes.armor]
  type = "Number"
  default = 0
  position = "top"
```

## Text

Basic text input.

```toml
[character.attributes.nickname]
  type = "Text"
  position = "left"
```

## LongText

Text area field, used for larger text descriptions.

```toml
[character.attributes.look]
  type = "LongText"
  position = "left"
```

## Resource

Numeric resource with both current and max values.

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

```toml
[character.attributes.wounded]
  type = "Checkbox"
  label = "Wounded"
  checkboxLabel = "Untreated wounds"
  default = false
  position = "top"
```

## ListMany
> [!Note]
> ListMany does not support the `default` property.

Multiple checkboxes with labels. ListMany does not support the "default" property at this time.

### Custom Labels
You can have an option to have a text input instead of a set label by setting its value to `[Text]`.

```toml
[character.attributes.list]
  # More configs
  options = [
    "[Text]"
  ]
```

### Multiple Checkboxes per Option
To enable multiple checkboxes for an option, add `|n` onto the end of the option.

```toml
[character.attributes.list]
  # More configs
  options = [
    "Afraid (-2 to engage)|3"
  ]
```

### Conditions
ListMany attributes can also be used as conditons. If you set `condition = true` in your attribute, any numeric modifiers in the condition labels will be available as modifiers during move rolls.

```toml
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
    "Insecure (-2 to defend)|3",
    "[Text]",
    "[Text]|4"
  ]
  position = "left"
```

## ListOne
Similar to ListMany, but uses a single-select inputs rather than multi-select checkboxes. Configuration is similar to ListMany, except it doesn't support conditions and does support default values.

```toml
[character.attributesLeft.status]
  type = "ListOne"
  label = "Status"
  description = "Character's current status"
  default = 2 # values are numeric, starting with 0 as the first option
  options = [
    "Healthy",
    "Wounded",
    "Near Death",
    "Unconscious",
    "Dying"
  ]
  position = "left"
```

## Roll

A single text field and a roll button to make a dice roll based on its value.

```toml
[character.attributes.damage]
  type = "Roll"
  label = "Damage"
  default = "d10"
  position = "left"
```
