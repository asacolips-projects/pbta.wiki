The PbtA system supports Playbooks as items, where you can set the starting Attributes of a playbook and its Item Grants, such as Moves and Equipment.

# Attributes
Attributes are all the actor sheet features a Playbook has, which were set up beforehand on the TOML with a `playbook` property set up on its sheet config.

## Making a Playbook-Specific Attribute
**Common to All Playbooks**

This will make the attribute to be hidden if the character has no playbook chosen.

```toml
[character.attributes.foo]
  playbook = true
```

**Playbook-exclusive**

This will make the attribute only show up if the character has the specific playbook.

The value accepts either the playbook's name or its slug, which should be preferred for modules that intend to support Babele localization.

```toml
[character.attributes.foo]
  # Playbook's Name
  playbook = "The Angel"
  # Alternatively, the Playbook's Slug
  playbook = "the-angel"
```

If you want to make an attribute to be exclusive between more than one playbook, you can set the attribute as an array of names/slugs instead. 

```toml
[character.attributes.foo]
  playbook = ["The Angel", "the-bruiser"]
```

# Item Grants
Item Grants are lists of items that are granted to an actor, either when the playbook is first added or when advancing.

## Grant Status
A list's "Grant" status sets if the items will be granted instantly (when the playbook is added to an actor) or when advancing (when a user clicks the Advance button).

If set for when advancing, you can set the earliest "advancement level" the list is displayed and and fine-tune when certain items are available.

## Repeatable
A list with the "Repeatable" checkbox checked will be displayed whenever its actor advances, assuming there are choices available to pick.