# Wall Attributes

These are the attributes recognized on tConfig walls, set either in the wall's `.ini` file or via wall-scripting code.

## Terraria Attributes

| Name | Type | Description |
|---|---|---|
| name | string | The name of the wall. This is generated from the filename in the case of custom walls. |
| id | int | Sets the ID of the wall. |
| DropName | string | Set to the name of what the wall drops when destroyed. |
| House | bool | Whether this wall is suitable for housing. |
| Blend | int | The ID of the wall that blends with this one (usually the same as its own ID). |

## tConfig Attributes

*No tConfig-specific attributes have been documented for walls yet.*

## See also
- [List of Walls](../lists/walls.md)
- [Tile Attributes](tile-attributes.md)
- [Wall Tutorial](../../tutorials/wall-tutorial.md)
- [Item Attributes](item-attributes.md)
