# How to Replace Original Textures

This tutorial will show you how to change original textures in Terraria. Yep, this is indeed possible and it is easy to do too, and only requires a tiny bit of code. If you want to have your own dirt tiles, for example, this is the only way to do it at the moment.

## Requirements

- At least a basic understanding of how mods work.
- tConfig must be installed correctly. See the [Install Guide](../getting-started/install-guide.md) if you have problems.
- You need at least tConfig v0.23.0. Always download the newest version available.

## Preparations

Before you can start, you have to create a blank file named `World.cs` in a subfolder of your mod called `Global`, if you haven't already. This file will contain all of our code. You also need an image of the texture you want to replace. Create a folder named `Gore` if you haven't already, and put your `.png` file in there.

## Textures of Original Tiles

Be warned: if you replace the dirt texture, all other textures that merge with dirt will look wrong! In this example, we assume our png file is named "StoneTexture". Now open `Global.cs` and insert this code:

```csharp
public void Initialize()
{
   Main.tileTexture[0] = Main.goreTexture[Config.goreID["StoneTexture"]];
}
```

The number in the brackets of `Main.tileTexture` contains the number of the tile you want to replace. Number zero is dirt, number one is stone, number two is grass, etc. For a full list, see [List of Tiles](../reference/lists/tiles.md). Also, you need to replace the name "StoneTexture" with whatever you named your png file, since this will replace the original file.

That's all, you're done!

## See also

- [Making Custom Textures](making-custom-textures.md)
- [List of Tiles](../reference/lists/tiles.md)
- [Tile Attributes](../reference/attributes/tile-attributes.md)
- [Install Guide](../getting-started/install-guide.md)
