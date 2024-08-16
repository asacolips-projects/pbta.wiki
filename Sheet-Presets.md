This is a list of presets for specific PbtA games.

# Apocalypse World
This preset is based on the [Apocalypse World](http://apocalypse-world.com/) rules written by D. Vincent Baker and Meguey Baker, published by Lumpley Games.

<details>
<summary>TOML</summary>

```toml
# Configure Rolls
rollFormula = "2d6"
statToggle = "Highlight"

# Define roll result ranges.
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

########################################
## CHARACTERS ##########################
########################################
# Define the character group.
[character]

  # Define stats.
  [character.stats]
    cool = "Cool"
    hard = "Hard"
    hot = "Hot"
    sharp = "Sharp"
    weird = "Weird"

  # Define attributes.
  [character.attributesTop]
    [character.attributesTop.harm]
      type = "Clock"
      label = "Harm"
      max = 6
    [character.attributesTop.armor]
      type = "Number"
      label = "Armor"
    [character.attributesTop.hold]
      type = "Resource"
      label = "Hold"
    [character.attributesTop.xp]
      type = "Xp"
      label = "Xp"
      max = 5

  # Define sidebar details.
  [character.attributesLeft]
    [character.attributesLeft.harmConditions]
      type = "ListMany"
      label = "Harm Conditions"
      options = [
        "Stabilized",
        "Shattered (-1COOL)",
        "Crippled (-1HARD)",
        "Disfigured (-1HOT)",
        "Broken (-1SHARP)"
      ]
    [character.attributesLeft.improvement]
      type = "LongText"
      label = "Improvement"
    [character.attributesLeft.hx]
      type = "LongText"
      label = "HX"
    [character.attributesLeft.look]
      type = "LongText"
      label = "Look"
    [character.attributesLeft.special]
      type = "LongText"
      label = "Playbook Special"

  # Define groups for moves.
  [character.moveTypes]
    basic = "Basic Moves"
    peripheral = "Peripheral Moves"
    class = "Class Moves"

  # Define groups for equipment.
  [character.equipmentTypes]
    gear = "Gear"
    barter = "Barter"

########################################
## NPCS ################################
########################################
# Define stats.
[npc]
  # Define attributes.
  [npc.attributesTop]
    [npc.attributesTop.harm]
      type = "Resource"
      label = "Harm"
    [npc.attributesTop.gender]
      type = "Text"
      label = "Gender"
    [npc.attributesTop.age]
      type = "Text"
      label = "Age"
      
  [npc.attributesLeft]
    [npc.attributesLeft.look]
      type = "LongText"
      label = "Look"
    [npc.attributesLeft.drive]
      type = "LongText"
      label = "Drive"

  # Define logical groups for moves.
  [npc.moveTypes]
    mc = "MC Moves"
  [npc.equipmentTypes]
    loot = "Loot"
```
</details>

# Masks
This preset is based on the [Masks](https://www.magpiegames.com/masks/) rules written by Brendan Conway and published by Magpie Games. It uses the [Creative Commons 4.0 license](https://creativecommons.org/licenses/by/4.0/).

<details>
<summary>TOML</summary>

```toml
# Configure Rolls
rollFormula = "2d6"
statToggle = "Locked"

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
[character]

  # Define stats.
  [character.stats]
    danger = "Danger"
    freak = "Freak"
    savior = "Savior"
    superior = "Superior"
    mundane = "Mundane"

  # Define attributes.
  [character.attributesTop]
    [character.attributesTop.heroName]
      type = "Text"
      label = "Hero Name"
    [character.attributesTop.xp]
      type = "Xp"
      label = "Potential"
      max = 5
    [character.attributesTop.momentUnlocked]
      type = "Checkbox"
      label = "Moment of Truth"
      checkboxLabel = "Unlocked"
      default = false

  # Define sidebar details.
  [character.attributesLeft]
    [character.attributesLeft.conditions]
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
    [character.attributesLeft.look]
      type = "LongText"
      label = "Look"
    [character.attributesLeft.abilities]
      type = "LongText"
      label = "Abilities"
    [character.attributesLeft.influence]
      type = "LongText"
      label = "Influence"
    [character.attributesLeft.moment]
      type = "LongText"
      label = "Moment of Truth"

  # Define groups for moves.
  [character.moveTypes]
    basic = "Basic Moves"
    playbook = "Playbook Moves"
    team = "Team Moves"
    adult = "Adult Moves"

  # Define groups for equipment.

########################################
## NPCS ################################
########################################
# Define stats.
[npc]
  # Define attributes.
  [npc.attributesTop]
    [npc.attributesTop.realName]
      type = "Text"
      label = "Real Name"
    [npc.attributesTop.generation]
      type = "Text"
      label = "Generation"
    [npc.attributesTop.conditions]
      type = "Text"
      label = "Conditions"

  [npc.attributesLeft]
    [npc.attributesLeft.drive]
      type = "LongText"
      label = "Drive"
    [npc.attributesLeft.abilities]
      type = "LongText"
      label = "Abilities"
    [npc.attributesLeft.conditions]
      type = "ListMany"
      label = "Conditions"
      description = "Choose all that apply:"
      options = [
        "Afraid",
        "Angry",
        "Guilty",
        "Hopeless",
        "Insecure"
      ]

  # Define logical groups for moves.
  [npc.moveTypes]
    villain = "Villain Moves"
```
</details>

# Rovers
This preset is based on the Rovers rules written by Catherine Ramen and published by Aviatrix Games. It uses the [Creative Commons 3.0 license](https://creativecommons.org/licenses/by/4.0/).


<details>
<summary>TOML</summary>

```toml
# Configure Rolls
rollFormula = "2d6"

# Configure stat toggle label and formula modifier.
[statToggle]
  label = "Scar"
  modifier = "-2"

# Define roll result ranges.
[rollResults]
  [rollResults.failure]
    range = "6-"
    label = "Miss"
  [rollResults.partial]
    range = "7-9"
    label = "Partial Success"
  [rollResults.success]
    range = "10-11"
    label = "Success"
      [rollResults.critical]
    range = "12+"
    label = "Critical Success!"

########################################
## CHARACTERS ##########################
########################################
# Define the character group.
[character]

  # Define stats.
  [character.stats]
    wit = "Wit"
    might = "Might"
    grit = "Grit"

  # Define attributes.
  [character.attributesTop]
    [character.attributesTop.terms]
    	type = "Clock"
      label = "Terms"
      max = 4
    [character.attributesTop.hp]
      type = "Resource"
      label = "HP"
    [character.attributesTop.armor]
      type = "Number"
      label = "Armor"
    [character.attributesTop.strain]
      type = "Clock"
      label = "Strain"
      max = 5
    [character.attributesTop.xp]
      type = "Xp"
      label = "Experience"
      max = 10
      
      # Define sidebar details.
  [character.attributesLeft]
    [character.attributesLeft.creds]
      type = "Number"
      label = "Creds"
      
    [character.attributesLeft.load]
       type = "ListMany"
      label = "Load"
      options = [
        "Light (1-3)",
        "Normal (4-5)",
        "Heavy (6)",
        "Encumbered (7-9)"
      ]
 
    [character.attributesLeft.look]
      type = "LongText"
      label = "Background Skills"

  # Define groups for moves.
  [character.moveTypes]
    service = "Service Skills"
    skills = "General Skills"
    muster = "Mustering Out"

  # Define groups for equipment.
  [character.equipmentTypes]
    gear = "Equipment"
    load = "No Load"

########################################
## NPCS ################################
########################################
# Define stats.
[npc]
  # Define attributes.
  [npc.attributesTop]
    [npc.attributesTop.hp]
      type = "Resource"
      label = "HP"
    [npc.attributesTop.armor]
      type = "Number"
      label = "Armor"
    [npc.attributesTop.damage]
      type = "Roll"
      label = "Damage"
      default = "d6"
    [npc.attributesTop.loot]
      type = "Text"
      label = "Loot"
  [npc.attributesLeft]
    [npc.attributesLeft.look]
      type = "LongText"
      label = "Look"
    [npc.attributesLeft.drive]
      type = "LongText"
      label = "Drive"
      
# Define logical groups for moves.
  [npc.moveTypes]
    gm = "GM Moves"
```
</details>

# One Shot World
[One Shot World](https://yochaigal.itch.io/oneshotworld) is written by Yochai Gal and uses the [Creative Commons 4.0](https://creativecommons.org/licenses/by/4.0/) license.

<details>
<summary>TOML</summary>

```toml
# Configure Rolls
rollFormula = "2d6"

# Configure stat toggle label and formula modifier.
[statToggle]
  label = "Disability"
  modifier = "-1"
  
# Define roll result ranges.
[rollResults]
  [rollResults.failure]
    range = "6-"
    label = "Miss"
  [rollResults.partial]
    range = "7-9"
    label = "Partial Success"
  [rollResults.success]
    range = "10+"
    label = "Success!"

########################################
## CHARACTERS ##########################
########################################
# Define the character group.
[character]

  # Define stats.
  [character.stats]
    str = "STR"
    int = "INT"
    con = "CON"
    dex = "DEX"
    wis = "WIS"
    cha = "CHA"

  # Define attributes.
  [character.attributesTop]
    [character.attributesTop.hp]
      type = "Resource"
      label = "Hit Points"

    [character.attributesTop.armor]
      type = "Number"
      label = "Armor"
    [character.attributesTop.damage]
      type = "Roll"
      default = "d4"
    [character.attributesTop.xp]
      type = "Xp"
      label = "Xp"
      max = 4

  # Define sidebar details.
  [character.attributesLeft]
    [character.attributesLeft.look]
      type = "LongText"
      label = "Look"
      
    [character.attributesLeft.goal]
      type = "LongText"
      label = "Personal Goal"
      
          [character.attributesLeft.drive]
      type = "LongText"
      label = "Drives"
      
    [character.attributesLeft.memory]
      type = "LongText"
      label = "A Memory that made you"
      
    [character.attributesLeft.knowledge]
      type = "LongText"
      label = "Area Knowledge"

  # Define groups for moves.
  [character.moveTypes]
    basic = "Basic Moves"
    class = "Class Moves"
    advances = "Advances"

  # Define groups for equipment.
  [character.equipmentTypes]
    gear = "Starting Gear"
    optional = "Optional Gear"

########################################
## NPCS ################################
########################################
# Define stats.
[npc]
  # Define attributes.
  [npc.attributesTop]
    [npc.attributesTop.hp]
      type = "Resource"
      label = "HP"
    [npc.attributesTop.armor]
      type = "Number"
      label = "Armor"
    [npc.attributesTop.damage]
      type = "Roll"
      label = "Damage"
      default = "d6"
      
  [npc.attributesLeft]
    [npc.attributesLeft.traits]
      type = "LongText"
      label = "Traits"
    [npc.attributesLeft.instinct]
      type = "LongText"
      label = "Intinct"
      
    [npc.attributesLeft.knacks]
      type = "LongText"
      label = "Knacks"

  # Define logical groups for moves.
  [npc.moveTypes]
    gm = "GM Moves"
```
</details>

# The Sprawl

<details>
<summary>TOML</summary>
```toml
# Configure Rolls
rollFormula = "2d6"
# statToggle = "Highlight"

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
[character]

  # Define stats.
  [character.stats]
    cool = "Cool"
    edge = "Edge"
    meat = "Meat"
    mind = "Mind"
    style = "Style"
    synth = "Synth"

  # Define attributes.
  [character.attributesTop]
    [character.attributesTop.harm]
      type = "Clock"
      label = "Harm"
      max = 6
    [character.attributesTop.cred]
      type = "Number"
      label = "Cred"
    [character.attributesTop.xp]
      type = "Xp"
      label = "Xp"
      max = 10

  # Define sidebar details.
  [character.attributesLeft]
    [character.attributesLeft.links]
      type = "LongText"
      label = "Links"
    [character.attributesLeft.contacts]
      type = "LongText"
      label = "Contacts"
    [character.attributesLeft.look]
      type = "LongText"
      label = "Look"

  # Define groups for moves.
  [character.moveTypes]
    basic = "Basic Moves"
    playbook = "Playbook Moves"

  # Define groups for equipment.
  [character.equipmentTypes]
    gear = "Gear"

########################################
## NPCS ################################
########################################
# Define stats.
[npc]
  # Define attributes.
  [npc.attributesTop]
    [npc.attributesTop.harm]
      type = "Resource"
      label = "Harm"
    [npc.attributesTop.gender]
      type = "Text"
      label = "Gender"
    [npc.attributesTop.age]
      type = "Text"
      label = "Age"
      
  [npc.attributesLeft]
    [npc.attributesLeft.look]
      type = "LongText"
      label = "Look"
    [npc.attributesLeft.drive]
      type = "LongText"
      label = "Drive"

  # Define logical groups for moves.
  [npc.moveTypes]
    mc = "MC Moves"
</details>
