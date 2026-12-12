# Projectile Attributes

These are the attributes recognized on tConfig projectiles, set either in the projectile's `.ini` file or via projectile-scripting code.

Two keys used in the mods checked aren't in the tables below. `frameOffsetX` and `frameOffsetY` appear in `.ini` files in the GodMode 3 folders (`Godly Smart Sphere Spawn.ini`), and Phlebas Moving Platforms sets `Config.projDefs.frameOffsetX[...]` in code, so they're likely projectile custom properties. Projectiles can also be created by name with `Projectile.NewProjectile(x, y, vx, vy, "Name", damage, knockback, owner)`, as Phlebas does; the examples on this wiki use the numeric type.

## Terraria Attributes

| Name | Type | Description |
|---|---|---|
| width | int | The width of the projectile's hitbox, in pixels. |
| height | int | The height of the projectile's hitbox, in pixels. |
| soundDelay | int | The delay until the projectile's sound plays when initialized. |
| melee | bool | Whether this projectile's damage is considered melee. Melee takes priority over ranged, which takes priority over magic. This means this is rarely used. |
| ranged | bool | Whether this projectile's damage is considered ranged. Melee takes priority over ranged, which takes priority over magic. |
| magic | bool | Whether this projectile's damage is considered magic. Melee takes priority over ranged, which takes priority over magic. |
| ownerHitCheck | bool | Whether or not the projectile needs line-of-effect between the owner and a potential target to hit it. |
| hide | bool | Whether to draw this projectile onscreen. |
| ignoreWater | bool | Whether passing through water impedes this projectile at all. |
| hostile | bool | Whether this projectile is considered hostile, meaning it will harm players and NPCs marked as friendly. |
| light | float | How much light this projectile emits while active. |
| penetrate | int | How many enemies the projectile will penetrate before disappearing. (Default: `1`) |
| tileCollide | bool | Whether this projectile ignores tile collisions, passing through them. (Default: `true`) |
| aiStyle | int | The behavior of this projectile while it exists in the world. See the [List of Projectile AI Styles](../lists/projectile-ai-styles.md) for more information. |
| alpha | int | The alpha blending applied to this projectile. 0 is fully opaque, while 255 is invisible. |
| type | int | The type value to refer to this kind of projectile. A value of -1 indicates this is a custom projectile. See the [List of Projectiles](../lists/projectiles.md) and the [Item & Projectile Tutorial](../../tutorials/item-and-projectile-tutorial.md) for more information. (Default: `-1`) |
| scale | float | A multiplier for how large to draw this projectile. (Default: `1f`) |
| timeLeft | int | The time in frames before this projectile disappears. Remember that there are 60 frames in one second. A value of 3600, for example, would be a full minute. (Default: `3600`) |
| name | string | The name of the projectile, expressed as a string. Note that the only time it is displayed in-game is when it kills a player, written in the death message (and possibly on a tombstone as well). (Default: `"Unnamed"`) |
| friendly | bool | Whether this projectile is considered friendly, meaning it will not harm players and NPCs marked as friendly. |
| damage | int | How much damage this projectile does when it collides with a valid target. |
| knockBack | float | The force of knockback that is applied when this projectile hits something. Remember that NPCs have resistance to knockback, while players do not. See the [NPC Attributes](npc-attributes.md) page for more information. |
| aiPretendStyle | int | How the projectile disappears on contact with a tile (particles). |
| active | bool | *undocumented* |
| ai | float[] | *undocumented* |
| direction | int | *undocumented* |
| frame | int | *undocumented* |
| frameCounter | int | *undocumented* |
| identity | int | *undocumented* |
| lastPosition | Vector2 | *undocumented* |
| lavaWet | bool | *undocumented* |
| localAI | float[] | *undocumented* |
| maxAI | int | *undocumented* |
| maxUpdates | int | *undocumented* |
| miscText | string | *undocumented* |
| netSpam | int | *undocumented* |
| netUpdate | bool | *undocumented* |
| netUpdate2 | bool | *undocumented* |
| numUpdates | int | *undocumented* |
| oldPos | Vector2 | *undocumented* |
| owner | int | *undocumented* |
| playerImmune | int[] | *undocumented* |
| position | Vector2 | *undocumented* |
| restrikeDelay | int | *undocumented* |
| rotation | float | *undocumented* |
| spriteDirection | int | *undocumented* |
| velocity | Vector2 | *undocumented* |
| wet | bool | *undocumented* |
| wetCount | byte | *undocumented* |
| whoAmI | int | *undocumented* |

## tConfig Attributes

*No tConfig-specific attributes have been documented for projectiles yet.*

## See also
- [List of Projectiles](../lists/projectiles.md)
- [List of Projectile AI Styles](../lists/projectile-ai-styles.md)
- [Item & Projectile Tutorial](../../tutorials/item-and-projectile-tutorial.md)
- [NPC Attributes](npc-attributes.md)
- [How to Use aiPretendType](../../tutorials/aipretendtype.md)
