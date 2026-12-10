# Tile Light Attribute

The `Light` attribute was added to the tConfig [Tile Class](../classes/tile-class.md) in version 0.27.1. Its purpose is to specify the amount and color of light emitted by a custom tile, set in the `.ini` file for that tile. See also the [Tile Attributes](tile-attributes.md) page, which lists `Light` and `Lighted` alongside every other tile attribute.

## Format

```ini
Light=float,float,float
Lighted=True
```

The values of `Light` are interpreted as float values representing the RGB components of the color of light emitted; integer values may be specified, but may have unintended results (see Examples below). They are intended to be in the range 0.0 to 1.0, with `Light=1.0,1.0,1.0` representing white light that approximates the amount of light emitted by a Torch from vanilla Terraria. `Light=0.0,0.0,0.0` is effectively no light at all. Values greater than 1.0 make the area of illumination bigger (brighter); values less than 1.0 make the area of illumination smaller (dimmer).

To convert RGB values from the usual 0-255 format, divide each value by 255 and use the (rounded) float result. Example:

```text
255,75,175 -> 1.0,0.29,0.69
```

`Lighted=True` is required for the tile to actually emit light; without it, or with it set to `False`, the tile will not be lighted. The same is true if `Lighted` is specified but `Light` is not - both attributes are needed together. (When an `.ini` file for a vanilla Terraria tile contains `Lighted=True`, it means the tile emits light as specified within the vanilla game code.)

## See also
- [Tile Attributes](tile-attributes.md)
- [Tile Class](../classes/tile-class.md)
- [List of RGB Values of Light Sources](../lists/rgb-light-sources.md)
- [How to Make a Custom Tile](../../tutorials/custom-tile.md)
- [How to Make a Weapon That Emits Light](../../tutorials/lighting-weapon.md)
