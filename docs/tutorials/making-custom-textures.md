# Making Custom Textures

This page is about drawing brand new sprites for your items, tiles, and NPCs. If you instead want to swap out one of Terraria's existing textures in code, see [How to Replace Original Textures](replacing-original-textures.md).

## Accessing the Game's Textures

If you want to make sure your new textures line up with characters and blocks in the game, or match existing color palettes, it's a good idea to use existing images as a template. You can get them by using the XNB Exporter tool by DontCare4Free and following the instructions included in the download.

## Making Your Own Textures

To make textures you'll need a graphics program that supports transparency for `.png` files. MS Paint doesn't have this, but there's a very capable free editor called Paint.NET that does. Or, if you are comfortable with another program, use that.

Open up a game texture in your chosen program that looks similar to what you want to make and use it as a template. Make sure areas that should be transparent are transparent, and not just white, and save/export a png with transparency to your Item, Tile, or NPC folder. It should have the same name as the Item, Tile, or NPC you are designing it for, and that Item, Tile, or NPC should have its `type` attribute set to `-1` (in most cases).

Be sure to have enough sprites in one file for the animation! The `(int) useAnimation` `.ini` attribute lets an NPC copy the animation of an existing NPC - not many people know this.

With that, you're set!

## Useful Tools

- **XNB Exporter** by DontCare4Free - extracts the game's own textures so you can use them as templates.
- **Paint.NET** - a really good (and totally free) graphics program which supports transparency in `.png`s (unlike MS Paint).

## See also

- [How to Replace Original Textures](replacing-original-textures.md)
- [Item Attributes](../reference/attributes/item-attributes.md)
- [Tile Attributes](../reference/attributes/tile-attributes.md)
- [NPC Attributes](../reference/attributes/npc-attributes.md)
