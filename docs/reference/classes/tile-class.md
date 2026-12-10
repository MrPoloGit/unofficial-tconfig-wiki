# Tile Class

The `Tile` class represents a single tile in the game world's tile grid (`Main.tile[x, y]`). It stores the tile's type, frame, liquid, and wall data.

## Properties

| Name | Type | Description |
|---|---|---|
| boolValues | byte (private) | Internal variable for efficient storage of boolean properties found in the Members section below. |
| type | ushort | Internal variable for efficient storage of boolean properties found in the Members section below. |
| frameNumber | byte | Current tile frame number for graphical variations. |
| frameX | short | The frame on the X axis (unconfirmed). |
| frameY | short | The frame on the Y axis (unconfirmed). |
| liquid | byte | Amount of liquid (0 = none, 255 = full tile). |
| wall | byte | Wall ID. |
| wallFrameNumber | byte | Current wall frame number for graphical variations. |
| wallFrameX | short | The wall frame on the X axis (unconfirmed). |
| wallFrameY | short | The wall frame on the Y axis (unconfirmed). |

## Members

| Name | Type | Description |
|---|---|---|
| checkingLiquid | bool | *undocumented* |
| lava | bool | Is the tile's liquid lava. |
| skipLiquid | bool | *undocumented* |
| type | ushort | Type ID of the tile. |

## Methods

### clone()

```csharp
object clone()
```

Produces a copy of the tile.

### isTheSameAs()

```csharp
bool isTheSameAs(Tile)
```

Whether the tile is the same as another one. Defined as having the same active state, then the same tile type, then the same frame if `frameImportant` is set.

## See also

- [tConfig Classes & Hooks Overview](tconfig-classes.md)
- [Tile Library](tile-library.md)
- [Tile Attributes](../attributes/tile-attributes.md)
- [List of Tiles](../lists/tiles.md)
