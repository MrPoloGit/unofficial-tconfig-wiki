# How to Make a New Armor Set (with Set Bonuses)

In this tutorial, we will cover how to make a new set of armor in Terraria and how to give that armor special functions. This tutorial assumes you already know how to make an item in Terraria and know the basics of modding with tConfig. There is also a separate tutorial, [How to Make Custom Armor](custom-armor.md), covering similar ground by a different author - it may be useful as an alternative or complementary walkthrough.

Estimated tutorial length: 10-15 minutes.

## Make the Folder You Need

If you installed tConfig and made an item, you likely already know where to find your mod file and how to make a standard ModPack. In case you don't know everything yet, here are the steps needed:

1. Navigate to `C:/My Documents/My Games/Terraria/`. This is the folder in which the game files and saves are located.
2. Create a new folder in the ModPacks folder called "SampleArmor". Create a folder inside that called "Item".
3. Open the "Item" folder you'll see in the Terraria root folder and copy the "Gold Greaves.ini", "Gold Chainmail.ini", and "Gold Helmet.ini" files to your "SampleArmor/Item" folder.
4. Rename the files to "Sample Helmet.ini", "Sample Chainmail.ini", and "Sample Greaves.ini" so the game will recognize it as a different set of armor.

## Make Your Graphics

Now that we have the main files for the armor, we will need some sprites too. Unfortunately, armor sprites are hard to make from scratch since you need to make some body parts multiple times to match the character animations used in Terraria.

Take an armor .png file to start with, since it's very hard to make armor sprites without an example. Suggested starting points:

1. Keep the gold armor sprites.
2. Or use the sprites from Surfpup's example modpack, the "Red Hero's Outfit".

When you modify them, make sure that you name the different parts to match the .ini file they correspond to. Be sure to keep the Head, Arms, Body, or Legs suffix on the files used for animation, or the game will not find them.

## Modifying the Armor .ini

Here is where the good stuff begins - this is where you'll start giving your armor your own touch. First, we're going to modify the "Sample Helmet.ini" file.

When you open the "Sample Helmet.ini" file you'll see a bunch of variables. Here are the most important ones you'll likely want to modify:

- The name in the brackets at the top still says "Gold Helmet". You'll have to change this to the exact name of your file (without the .ini extension) or it will not work. For this mod, we change that to "Sample Helmet".
- The **defense** variable tells the game how much defense this gives you. In this tutorial we'll make an armor slightly better than gold, so change the `defense` variable to `5`.
- The **headSlot** variable: if you are using custom graphics, change this to `-2`. If you want to keep the Gold Armor sprite, leave it as is.
- The **height** variable can be kept as-is so the helmet keeps the size of the Gold Helmet.
- **maxStack** shows the game how many of the item you can stack in one slot. Since this is armor, you probably want to keep this at `1`.
- **scale** shows the game at what scale the sprites are made. You can keep this at `1`.
- The **type** variable: if you changed the inventory-icon sprite, you need to change this to `-1`; if you haven't, keep it as-is.
- **useAnimation** tells the game to use the armor animation with this item - keep it as-is.
- **useTime** can also be kept the same; for armor, it's best left alone.
- The **value** attribute notes the item's value in copper coins. We will change this to `30000` for our mod since it's slightly better than gold (which is 70000).
- The **width** attribute can be kept the same too.

Now that you've modified the main attributes of your armor, you'll want to make it craftable the way you want. The last part of the file determines how you can craft the item:

- **Amount** sets how much of the item you'll get from the recipe. We will keep this at `1` for the helmet.
- **needWater** tells the game if you need to be close to water to craft it. Leave this on `false` unless you're planning on making some underwater-type armor.
- **Items** tells the game what is needed to craft the new piece of armor. For this armor we'll use:

```ini
[Items]
Gold Bar=25
Silver Bar=10
Iron Bar=5
```

Now the helmet will cost 25 Gold Bars, 10 Silver Bars, and 5 Iron Bars to make.

- **Tiles** tells the game what tile is used to craft the item. Since it's Anvil for all other armors, we'll keep this at Anvil too.

Congratulations on making your own helmet! Now that you've made this one, take a look at the other .ini files for the armor pieces - they're almost exactly the same. You can use the same steps for all three items.

## Coding Your Effects!

Now that you've finished this, you probably want to know: "But how can I make myself invisible, able to breathe underwater, and immune to lava when wearing this?" Well, that's the next point - you need to do that with code.

First, make a .cs file for your armor: you'll need a "Sample Helmet.cs" file, a "Sample Chainmail.cs" file, and a "Sample Greaves.cs" file, placed in the same directory as all your other armor files.

When you have made the files, add this basic outline for effects on the wearer:

```csharp
public static void Effects(Player player) {



}
```

That's the very small standard code you'll need in your files, but it does not make your armor overpowered yet - not yet.

The next thing you want to add to one of your files (most people use the Chainmail file for this) is:

```csharp
public static void SetBonus(Player player) {


}
```

This tells the game what the set bonus is. Like said before, only add this to ONE of your files - most people put it in the Chainmail file.

The difference between the two: `Effects` applies even when you only wear that single piece of armor, while `SetBonus` only applies when you have the whole set equipped.

For the game to know which pieces belong to the same set, give all three `.ini` files a matching `setName` attribute (e.g. `setName=Sample`). See the [Item Attributes](../reference/attributes/item-attributes.md) page for details.

For this mod, we are going to give the player +1 melee crit chance for every piece of armor worn, and make the player invulnerable to lava when the full set is equipped.

First, the "Sample Helmet.cs" file, which currently looks like this:

```csharp
public static void Effects(Player player) {


}
```

To give an extra chance of a critical hit when melee attacking, add the following code:

```csharp
player.meleeCrit += 1;
```

You can add that between the braces in all three files. (If you want one piece of armor to give a bigger boost, you can change the `+= 1` to, for example, `+= 2`.)

Now for the set bonus in the "Sample Chainmail.cs" file, which currently looks like this:

```csharp
public static void Effects(Player player) {

    player.meleeCrit += 1;
} 

public static void SetBonus(Player player) {

    
}
```

We are going to add the following between the braces of `SetBonus`:

```csharp
	player.setBonus = "Rocket Boots Effect!";
	player.canRocket = true;
```

Now that's what you'd call armor! It gives you +1 melee crit chance per item, and lets you fly with rockets on a full set. You can experiment further with different attributes documented elsewhere on the wiki.

## Finishing Up

We're almost done - we just need to test it in-game! Save your changes to the files, then open the game:

1. Click "tConfig Settings" on the main screen.
2. Find "SampleArmor" and change it to "on".
3. Restart the game with the button provided (to update the changes).
4. Load a world, and it should show up when you're at an anvil.

That's it! It's actually very simple and fast once you get the hang of it.

## See also

- [How to Make Custom Armor](custom-armor.md)
- [How to Make an Accessory](accessory.md)
- [How to Make a Basic Item](basic-item.md)
- [Player Attributes](../reference/attributes/player-attributes.md)
