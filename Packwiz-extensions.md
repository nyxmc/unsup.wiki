# Packwiz extensions

## Flavor groups

To provide support for unsup's "flavor groups" in a Packwiz manifest, you can add a structure like the following to a file named `unsup.toml`:

```toml
enable_flavor_groups = true

[flavor_groups.rendering_mod]
name = "Rendering Mod"
description = "Which rendering mod you'd like to use.\nIncreases or decreases performance depending on choices."
side = "client"
[[flavor_groups.rendering_mod.choices]]
id = "no_rendering_mods"
name = "None"
description = "No rendering mods."
[[flavor_groups.rendering_mod.choices]]
id = "sodium"
name = "Sodium"
description = "Installs Sodium and Indium, greatly increasing performance."
[[uns.flavor_groups.rendering_mod.choices]]
id = "iris"
name = "Iris"
description = "Installs Sodium, Indium, and Iris, increasing performance and providing support for OptiFine shaderpacks."
[[flavor_groups.rendering_mod.choices]]
id = "canvas"
name = "Canvas"
description = "Installs Canvas, providing support for Canvas shaderpacks."

[flavor_groups.hard_mode]
name = "Hard Mode"
side = "both"
choices = ["hard_mode_off", "hard_mode_on"]
```

To inform unsup that an unsup manifest exists, you must add this to the `versions` section in pack.toml:

```toml
unsup = "0.2.0"
```

This extends Packwiz' existing optional mod support. So, to an existing optional metafile, you can configure which unsup flavor it belongs to:

```toml
[option]
optional = true
default = false
[unsup]
flavor = "hard_mode_on"
```

You can use an array to add the mod to multiple flavors.

Any optional mods that do *not* have this section will have a flavor group automatically generated for them, named after the optional mod and with two choices, to turn it on or off. This will render as a checkbox in the GUI.

Note that flavor names are globally unique, and if two flavor groups both specify a choice of the same ID, they will interfere.

If Packwiz adds support for optional mod groups, unsup will gain support for this and this functionality will be deprecated.