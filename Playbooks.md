# Attributes
Attributes are all the non-Move features a Playbook has and have already been set up on the . On the PbtA system, you can set an attribute to be displayed only if an actor has a specific playbook.

To have an attribute show up under the Attributes tab, the attribute must have a `playbook` property set up on its sheet config.

## Making a Playbook-Specific Attribute
### Common to All Playbooks
This will make the attribute to be hidden if the character has no playbook chosen.

```toml
[character.attributes.foo]
  playbook = true
```

### Playbook-exclusive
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