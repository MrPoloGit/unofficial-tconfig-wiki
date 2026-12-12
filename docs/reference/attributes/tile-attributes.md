# Tile Attributes

These are the attributes recognized on tConfig tiles, set either in the tile's `.ini` file or via tile-scripting code.

## Terraria Attributes

| Name | Type | Description |
|---|---|---|
| name | string | The name of the tile. This may not be displayed in-game, since tiles don't seem to have a name when you mouse over them. |
| id | int | The type of tile this is. This behaves identically to the `type` attribute that items have. Set it to -1 to indicate a custom tile, or set it to another value to mimic an existing one. See also the [List of Tiles](../lists/tiles.md). |
| DropName | string | The name of the item that the tile drops. |
| House | bool | Whether the block can be used as part of a house. |
| Width | int | The width of the image in tiles. A tile is equal to 16 pixels, with a space of two pixels between each tile. See [How to Make a Custom Tile](../../tutorials/custom-tile.md) for more information, as it has graphical examples of this system. |
| Height | int | As above, but for height. |
| PretendType | int | Set this to an integer equal to the ID of an existing item type to make your item's behavior mimic the behavior of the vanilla item. Example: `PretendType=426` will cause an item to copy the behavior of the weapon, the Breaker Blade! Any tile whose `.ini` includes `pretendType` will revert to the said type if the world is loaded while the mod is disabled. |
| furniture | string | Whether the tile counts as a table, chair, door, or torch. |
| pick | float | A multiplier that affects how powerful a pick is at breaking this tile. |
| axe | float | A multiplier that affects how powerful an axe is at breaking this tile. |
| hammer | float | A multiplier that affects how powerful a hammer is at breaking this tile. |
| minPick | int | The minimum value an item's `pick` value must have to break this tile. See [Item Attributes](item-attributes.md) for more information. |
| Pick | int | Set under `[Stats]` in Minecarts and Mystic Horizons (for example `Pick=50` on a rail). Not in the table above; how it differs from `minPick` is not confirmed by the folder (untested). |
| minAxe | int | The minimum value an item's `axe` value must have to break this tile. See [Item Attributes](item-attributes.md) for more information. |
| minHammer | int | The minimum value an item's `hammer` value must have to break this tile. See [Item Attributes](item-attributes.md) for more information. |
| Lighted | bool | When true, the tile can emit light. The amount and color of light is controlled by the tConfig `Light` attribute (see the tConfig Attributes section below, and the dedicated [Tile Light Attribute](light-attribute.md) page); if it is not present, the tile emits no light. |
| MergeDirt | bool | Whether the tile is sprited to have dirt-merging tiles. |
| Cut | bool | Whether the tile can be cut with any item. Grass, vines, cobwebs, flowers, and herbs all have this set to true. |
| Alch | bool | Herbs have this attribute set to true. It appears to make the game check whether the seeding conditions have been met. |
| Shine | int | Whether the tile sparkles by itself. This value, specifically, is used to determine the probability of a sparkle dust being generated. Lower numbers produce sparkles more frequently, but must be greater than 0 to produce any at all. |
| Shine2 | bool | Whether the tile enhances light. |
| Stone | bool | Whether the tile is sprited to have stone-merging tiles. |
| WaterDeath | bool | Whether the tile is removed when it collides with water. |
| LavaDeath | bool | Whether the tile is removed when it collides with lava. |
| Table | bool | Whether the tile acts like a table does. |
| BlockLight | bool | Whether all light is blocked by this tile. |
| NoSunLight | bool | Whether sunlight is blocked by this tile. |
| Dungeon | bool | Whether the tile counts as a dungeon tile, e.g. Pink Dungeon Brick. Also makes tiles bomb-proof! |
| SolidTop | bool | Whether the top of this tile is considered solid, for the purposes of placing objects on it. |
| Solid | bool | Whether this entire tile is considered solid, blocking all forms of movement. |
| NoAttach | bool | Whether other tiles (such as torches) can attach to the tile. |
| NoFail | bool | Whether this tile will always be able to be broken in one hit. |
| FrameImportant | bool | A variety of effects - if your tile won't stay placed, try this. Determines if the tile should stay on a single frame, like on/off torches, where going to the wrong frame makes it look wrong. |
| mech | bool | Whether the tile is affected by wires. |
| placeOn | string | Specifies where the tile has to be placed (`solid`, `solidTop`, `wall`, `side`, `ceiling`). |
| doorType | string | Specifies whether the door is open or closed (`open`, `closed`). |
| doorToggle | string | Specifies which tile the door toggles to when switched - you need both a closed and an open tile. |

## tConfig Attributes

| Name | Type | Description |
|---|---|---|
| Light | float,float,float | Colored light that the tile emits (RGB values). Must have `Lighted=True` to have any effect. The values are effectively multipliers of the light emitted by a Torch. See the dedicated [Tile Light Attribute](light-attribute.md) page for full details and examples. |
| code | string | Specify a specific `.cs` file for the tile. This can help you avoid needing to copy multiple `.cs` files for tiles with the exact same scripted functionality. (Note: the `.cs` file must be in the same directory as the tile, or the tile won't use its code.) |
| PlaceOn | string | Space-separated list of the surfaces the tile can be placed on, e.g. `solid solidTop wall side`, `wall`. Used by Awesome Christmas, YYY Holotiles Static Set, ZZZZ Holo The Everything and ZZZZ WireStuff. The accepted words are not listed here (untested). |
| alpha | int | The alpha blending value of the tile's sprite, mirroring the `alpha` attribute already documented for [Items](item-attributes.md), NPCs, and Projectiles. Confirmed in use (`alpha=0`) on Avalon's "Dragon Scale" and "Shadow Scale" tiles. |

Example `Light` values:

```ini
Light=1.0,1.0,1.0  ; emits the same white light as a Torch (also, Light=1,1,1 works)
Light=0.6,1.0,0.6  ; emits a greenish light in the same range as a Torch
Light=6,10,6       ; lights an area roughly 10x that of a Torch, tinted green at the edges
```

## See also
- [Tile Light Attribute](light-attribute.md)
- [List of Tiles](../lists/tiles.md)
- [Item Attributes](item-attributes.md)
- [How to Make a Custom Tile](../../tutorials/custom-tile.md)
- [How to Create a Custom Interface for Tiles](../../tutorials/custom-tile-interface.md)
