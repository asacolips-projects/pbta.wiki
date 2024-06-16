# Getting Started
The **Powered by the Apocalypse** (PbtA) system for Foundry VTT is a generic system that is built as a framework to allow you to build out character sheets for _most_ systems that would be considered PbtA, assuming they include playbooks, character advancement, and a 2d6 (or similar, such as 2d10 or d6+d8) core mechanic that revolves around ranges of success.

This guide will help you configure the system so that you can run campaigns in your preferred setup. Generally, you should only have to complete the steps in this guide once when creating a new world.

![image (3)](https://github.com/asacolips-projects/pbta/assets/5288872/f0891a82-2b80-4225-b9eb-87faca7fc131)

## Configuring Your World
The PbtA system is built so that you can configure your character sheets to have custom stats, attributes, details, moves, and equipment. All characters share the same basic character sheet structure, which needs to be created by the GM using the system's settings.

You can configure your world by going to the gear tab in Foundry's right sidebar, clicking the **Configure Settings** button, and then going to the **System Settings** tab. From there, click the **PbtA Sheet Configuration** button to open up the character sheet editor.

![image (5)](https://github.com/asacolips-projects/pbta/assets/5288872/76cc203c-db2c-484e-9f23-20a5d4a7dd9c)

> [!Tip]
> ### What is TOML?
> 
> TOML is [Tom's Obvious, Minimal Language](https://github.com/toml-lang/toml) and is very similar to working with an INI file. This system uses it due to how much easier it is to read than JSON while not having strict indentation or spacing rules.
> 

### TOML Basic Syntax

The basic syntax of TOML for the sheet configuration uses the following structure:

* `# Comment` - Turn any line into a comment that gets ignored by prefixing it with #
* `variable = "value"` - Any variable can be assigned a value by setting it equal to some value. Numbers  or true/false can be written directly, while text/strings should be in " quotation marks. Variable names should be machine-safe (letters, numbers, and hyphens only). The following types of values are supported:
  * **String:** `"value"` - Any text value enclosed in `"` marks. This is the most common type used in sheet configuration, and will also work for numbers. When in doubt, enter your value as a string surrounded by quotation marks.
  * **Number:** `0` - Numeric values can be entered without `"` marks.
  * **Boolean:** `true` - Boolean values can be entered as either `true` or `false`. Most commonly used for default values on checkbox attributes.
  * **Array:** `["Apple", "Orange", "Banana"]` - Arrays of values, such as options for checkboxes. Arrays are a bit more advanced and will be covered later in the **Character Sheets** section.
  * **Subgroup:** Rather than having a value assigned directly, an option can be set as a subgroup, following the rules for writing groups listed below. More details and examples of groups and subgroups will be shown in the **Character Sheets** section.
* `[group]` - Groups can be defined with `[` and `]` around the group name. Groups can also be nested. Indentation of group children is not required, but is recommended for legibility. Nested groups need to include the parent group's prefix and a period, such as `[group.subgroup]`. Sub groups should be machine-safe similar to variable names.

# Making Changes to Existing Worlds

If you have to make changes to your world's sheet settings after you've already created actors, you can return to the PbtA Sheet Configuration settings and make the changes that you need.

> [!Warning]
> ### Make a backup first!
> Making changes to your sheet configuration after there are already actors and items using the configuration is inherently risky. Always make a backup of your world before changing the sheet configuration if you have existing actors and items.

Most changes should be safe to implement (such as adding new attributes or changing the label of existing attributes), but some changes are more severe and could cause partial data loss on  your actors. Whenever you click the **Save Configuration** button, you will be given a second prompt called **Confirm Changes** that will outline what changes are expected to occur and you'll have three options: Confirm, Confirm + Update, or Cancel.

Here's an example of what that looks like:

![image (4)](https://github.com/asacolips-projects/pbta/assets/5288872/9f42d292-8044-40e9-976f-1f33c012abb1)

## Options to Confirm the Changes

There are three options when you've read through the changes and are ready to confirm them:

* **Confirm:** This will update your system's configuration, but it will not retroactively apply those changes to existing actors. However, in most cases you'll want to apply those updates to existing actors using the next option. This can be useful if you have a large number of actors, as it may be better to save the changes immediately and update the actors later with a macro (contactk me at `asacolips#1867` in Discord for assistance on that).
* **Confirm + Update:** This will update your system's configuration and apply those changes to existing actors and tokens. You'll usually want to take this route, but make sure to backup your world first.
* **Cancel:** This will exit the dialog without saving changes.

## Destructive Changes

The following changes will cause data loss for any attributes listed under them if you choose the Confirm + Update option:

* **Deletions:** Any attributes flagged for deletion will be deleted from actors.
* **Type changed** **(attribute will be reset):** Some type changes (such as changing from Text to Clock) will cause those attributes to be deleted and then recreated with empty data. However, if the "attribute will be reset" portion isn't present, those attributes will be fine due to the data being compatible (such as going from a Clock to a Resource).

## Safe Changes

Most other change types are safe to do. For example, adding new stats, attributes, or move types won't cause data loss since you're only updating actors to have new options. Similarly, changing the label or description on attributes will not cause data loss.

