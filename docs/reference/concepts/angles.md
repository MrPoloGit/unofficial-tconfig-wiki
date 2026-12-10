# Angles

Angles in Terraria are used to position items when using or holding them. This is done via the `Player.itemRotation` property. This page covers what these angles actually are, and how to use them.

This article assumes you have a good knowledge of measuring angles in radians.

## Basics

### Angles on a player

Angles are measured in radians, with zero being the horizontal in the direction the player is facing. When the player faces left, the angles follow the diagram described in the original wiki (an image that was lost in migration); when facing right, the angles are exactly the same, but still relative to the direction the player is facing, so effectively a mirror image.

When used with items, the sprite is rotated through the angle. An item pointing at `pi` radians is not just pointing in the opposite direction to the one the player is facing - it will also appear upside down.

## Getting Angles

The angle most commonly needed is the one between the player and the mouse. Both player position and mouse position can be found from the Terraria classes. The following code sets an item to point at the mouse. It can easily be adapted to do anything else, using the angle given in `itemRot`:

```csharp
float mX = (float)(Main.mouseX + Main.screenPosition.X);
float mY = (float)(Main.mouseY + Main.screenPosition.Y);
float pX = player.position.X + player.width * 0.5f;
float pY = player.position.Y + player.height * 0.5f;

float itemRot = (float)Math.Atan2(mY - pY, mX - pX);
if (player.direction == -1) itemRot -= (float)Math.PI;

player.itemRotation = itemRot;
```

In the code, `(mX, mY)` is the Cartesian coordinate of the mouse (adjusted to be absolute coordinates within the world), and `(pX, pY)` is the coordinate of the center of the player. Note that `player.position.*` is actually the top-left corner of the player sprite, so it is adjusted to the center.

The code also takes into account the player's direction: if the player is looking left, the angle is rotated through `pi` radians.

## Problems with Angles

While angles themselves are fairly simple, positioning items on the player is not. Simply copying and pasting the above code will result in the item being off-center, and sometimes nowhere near the player.

## See also

- [Randomization](randomization.md)
- [Collision Class](../classes/collision-class.md)
- [Item Attributes](../attributes/item-attributes.md)
