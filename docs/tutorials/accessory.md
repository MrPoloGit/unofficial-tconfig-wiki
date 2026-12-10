# How to Make an Accessory

This tutorial is designed for people who want to make an accessory for Terraria.

A video tutorial, "Terraria tConfig Modding Tutorial 5 - Custom Accessory", originally accompanied this page.

## Requirements

- [How to Make a Basic Item](basic-item.md)
- How to Decompile Terraria (not covered on this wiki)

## Making the Accessory

Here is the format you need. There are some changes from a basic item:

```ini
[Stats]
width=10
height=14
type=-1
maxStack=1
toolTip=Creates a grid on screen for block placement
toolTip2=Increases block placement range
scale=1
value=2500
accessory=true
rare=3
[Recipe]
Amount=1
needWater=False
Items=1 Ruler,1 Toolbelt
Tiles=Tinkerer's Workshop
```

This is the "Toolbelt With Ruler.ini" file. You will need a picture with the same name as the file.

Basically, there are only three differences from a regular item file:

- **accessory** determines whether the item is allowed in the accessory slot and whether it can receive accessory reforges. Can only be stated as true or false.
- **toolTip2** is the second line for the tooltip.
- **rare** is the rarity value. Natural rarity is shown by looking at the color of an item's title without modifiers.

Now we have to make a new file.

## The Effects

Create a new file. For this item, it is named "Toolbelt With Ruler.cs". This code is put into the file:

```csharp
public static void Effects(Player player) {
	player.rulerAcc = true;
	player.blockRange = 1;
}
```

This adds two effects:

- **rulerAcc** is the block grid layout.
- **blockRange** increases your block range by 1 block, like the toolbelt.

If you want to have an effect like the Band of Regeneration, you have to add a line of code to the .ini file. For the Band of Regeneration, you would add `lifeRegen=x` (where x is the regen value).

## If You Want Effects of Other Accessories...

Depending on how decompiling worked, you might have an Item.cs file.

1. Find your accessory in that file or on the item list.
2. Remember the number next to it (its type).
3. In the Player.cs file, search for `type == (the number you remembered)`.
4. Copy the effect (`this.effect = blahblah`).
5. Paste it under the effects statement in your `[NameHere].cs`.
6. If you can't find it in the Player.cs file, look for effects on the initializer you found in Item.cs and put it in the Stats part of the `[NameHere].ini` file.

## See also

- [How to Make a Basic Item](basic-item.md)
- [How to Make Custom Armor](custom-armor.md)
- [How to Make a New Armor Set (with Set Bonuses)](custom-armor-set.md)
- [Player Attributes](../reference/attributes/player-attributes.md)
