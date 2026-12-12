# NPC Attributes

These are the attributes recognized on tConfig NPCs, set either in the NPC's `.ini` file or via NPC-scripting code.

Some `.ini` keys used by NPC mods are tConfig custom properties, not Terraria attributes, and aren't in the tables below. They're listed in the [Classes & Hooks reference](../classes/tconfig-classes.md#npc): `animationType`, `frameCount`, `soundHitName`, `soundKilledName`, `baseGravity`, `maxGravity`, `dontRelocate`, `dontDrawFace`, `dontDisplayLifeText`, and `texture`. Debuff immunities are set under `[Buff Immunities]`, for example `Confused=True`, as described in the table below.

NPCs can also be spawned by name, `NPC.NewNPC(x, y, "Crystal Knight")`, as ZZZ Fighter does, in addition to the numeric type form.

## Terraria Attributes

| Name | Type | Description |
|---|---|---|
| netAlways | bool | *undocumented* |
| buffImmune | bool[] | Whether a particular buff may be placed on this NPC. (Default: `buffImmune[31] = true`) |
| lifeRegen | int | How much life the NPC regenerates each second. |
| npcSlots | float | How many slots this NPC takes up in memory storage. There is a hard cap of 200 onscreen at once. Different monsters contribute different amounts. For example, bosses have a number very close to this cap to prevent monsters from spawning during a fight. (Default: `1f`) |
| lavaImmune | bool | Whether this NPC is harmed by lava or not. |
| townNPC | bool | Whether this NPC can live in a house or not. |
| friendly | bool | Whether this NPC deals damage when it collides with a player. |
| behindTiles | bool | Whether this NPC will be drawn behind tiles. This is used for enemies like the Man Eater; it is drawn behind tiles but in front of walls. |
| boss | bool | Whether this NPC is considered a boss. This changes the background music, among other things. |
| noTileCollide | bool | Whether this NPC ignores tile collisions. |
| alpha | int | An integer value representing the alpha blending for this NPC when drawn. |
| color | Color | A color overlay to draw on the NPC, represented as an (R,G,B) value. (Default: `default(Color)`) |
| knockBackResist | float | How resistant this NPC is to knockback. See the `knockBack` entry on the [Item Attributes](item-attributes.md) page for more information. This value may be a multiplier. |
| name | string | Sets the name of the NPC. Prioritized over the filename. (Default: `"Unnamed"`) |
| displayName | string | The name of the NPC which is displayed when you mouse over it. (Default: `""`) |
| noGravity | bool | Whether this NPC is affected by gravity. |
| scale | float | A multiplier for how large to draw this NPC's sprite. (Default: `1f`) |
| soundHit | int | Which sound to play when this monster is damaged. See the [List of Sounds](../lists/sounds.md) for more information. |
| soundKilled | int | Which sound to play when this monster is slain. See the [List of Sounds](../lists/sounds.md) for more information. |
| timeLeft | int | This may be so the NPC lasts only a short duration before disappearing. Effects unknown. (Default: `NPC.activeTime`) |
| type | int | A unique identifier assigned to this NPC so that other things can refer to it. Set it to -1 to indicate a custom NPC. See the [List of NPCs](../lists/npcs.md) for more information. (Default: `-1`) |
| value | float | How many coins the NPC drops on death. |
| height | int | The height of this NPC's hitbox, in pixels. |
| width | int | The width of this NPC's hitbox, in pixels. |
| aiStyle | int | Which default AI behavior this NPC exhibits. See the [List of NPC AI Styles](../lists/npc-ai-styles.md) for more information. |
| damage | int | How much damage this NPC does when touching the player. |
| defense | int | How much defense this NPC has. Remember that every 2 points of defense lowers incoming damage by 1. |
| lifeMax | int | The maximum amount of life this NPC may have. |
| Music | int | The music that is playing when the NPC is alive. This is a cool feature for bosses. |

## tConfig Attributes

| Name | Type | Description |
|---|---|---|
| hostile | bool | The NPC-side counterpart to the projectile `hostile` attribute (see [Projectile Attributes](projectile-attributes.md)): whether the NPC can damage other NPCs marked as friendly. Confirmed in use (set to `False`) on Avalon's "Navigator" town NPC, alongside `friendly=True`. |
| dontTakeDamage | bool | Set to true to make the NPC immune to all damage. Confirmed in use on Avalon's "Oblivion Phase 1 Dead" and "UODead" (dead-body prop NPCs that linger after a boss fight). |
| yoffset | int | A vertical pixel offset applied when drawing the NPC, letting its sprite be shifted up/down without changing its hitbox. Confirmed in use on Avalon's "Protector Wheel". |
| noFallDamage | bool | Used by Poro's MWNN Mod's NPC files (`noFallDamage=true` on Alpha). Its meaning isn't confirmed by any other mod in the folder (untested). |
| canFloat, canDrown, canBounce | bool | Used by Poro's MWNN Mod's NPC files (for example `canFloat=true`, `canBounce=false`). Not confirmed by other mods (untested). |
| hurtByTileType | hex | Used by Poro's MWNN Mod's NPC files (`hurtByTileType=0xaa`). Not confirmed by other mods (untested). |
| [Buff Immunities] | | Section marker. Lets you make an NPC immune to specific buffs/debuffs **by name** instead of via the numeric `buffImmune` bool array above - e.g. `Confused=True` under a `[Buff Immunities]` section makes the NPC immune to Confusion. Shown by example (with no prose explanation) in the [Enemy NPC Tutorial](../../tutorials/enemy-npc.md); confirmed in heavy use across Avalon's NPCs (e.g. `Freeze=True`, `Poisoned=True`, `On Fire!=True`). |

## See also
- [List of NPCs](../lists/npcs.md)
- [List of NPC AI Styles](../lists/npc-ai-styles.md)
- [Item Attributes](item-attributes.md)
- [Enemy NPC Tutorial](../../tutorials/enemy-npc.md)
- [How to Create a Town NPC](../../tutorials/town-npc.md)
