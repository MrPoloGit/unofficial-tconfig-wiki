# How to Make a Weapon That Emits Light

To make a weapon emit light while it is being used, put the following code in the weapon's .cs file:

```csharp
public void UseItemEffect(Player player, Rectangle rectangle)
{
    Lighting.addLight((int)((player.itemLocation.X + 6f + player.velocity.X) / 16f), (int)((player.itemLocation.Y - 14f) / 16f), 0.1f, 0.1f, 0.6f);
}
```

`UseItemEffect` is called continuously while the item is in use, so calling `Lighting.addLight` here makes the weapon emit light for as long as it's being swung or used. The last three float parameters passed to `addLight` are the red, green, and blue components of the light's color - see the [List of RGB Values of Light Sources](../reference/lists/rgb-light-sources.md) for reference values to match existing in-game light sources.

## See also

- [How to Make a Custom Weapon](custom-weapon.md)
- [Item & Projectile Tutorial](item-and-projectile-tutorial.md)
- [List of RGB Values of Light Sources](../reference/lists/rgb-light-sources.md)
