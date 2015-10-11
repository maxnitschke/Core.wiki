###Creating a Zone

In Core you select zones by using the **golden axe**.

* **Left-clicking** a block with the golden axe sets the **first point**.
* **Right-clicking** a block with the golden axe sets the **second point**.

`/s e <range>` will expand the region `<range>` blocks the direction you look at.

Once you finished your selection feel free to type in `/zone create <name>` to create the zone!

###Modifying a Zone

The 2 most important settings (build and interact) are set to false by default. This only allows members of the zone to build / interact. If you want to modify those or other settings you go with the following command:

`/zone edit <zone> <setting> <value>`

You may always have a look at your zone after you're done by using: `/zone info <name>`

###Settings

|=Command                        |=Permission(s)
| /kick <player> [reason] | core.kick
| /tempban <player> <time> <unit> <reason> | core.tempban \\ core.tempban-unlimited