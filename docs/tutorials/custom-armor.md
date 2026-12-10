# How to Make Custom Armor

This tutorial covers how to make a custom set of armor pieces (helmet, body, and legs), give them a graphic, and add special effects and set bonuses through code. There is also a separate tutorial, [How to Make a New Armor Set (with Set Bonuses)](custom-armor-set.md), covering the same ground from a different author's perspective - it may be useful as an alternative or complementary walkthrough.

## Making Custom Armor .ini Files

1. Make sure you have an "Item" folder within your modpack folder.
2. Create a new .ini file within that folder called "Greenium Helm.ini".
3. Add the following code to the file from step 2:

```ini
[Stats]
width=18
height=18
type=-1
useAnimation=100
useTime=100
maxStack=1
scale=1
defense=16
headSlot=-2
;set as -2 for custom armor pieces
toolTip= Greenium armor contains certain special 'Properties'...
rare=4
setName=Greenium
;for setBonus items
value=150000
className=Item
[Recipe]
Amount=1
needWater=False
Items=20 Greenium Bar
Tiles=Iron Anvil
;set as whatever you want it to be
```

4. Do the same thing with legs ("Greenium Greaves.ini") and chest ("Greenium Chainmail.ini"), using `legSlot=-2` and `bodySlot=-2` instead of `headSlot=-2`.
5. The body piece needs two additional lines of code, marked "EXTRA" in the following snippet. Add them so your "Greenium Chainmail.ini" script looks as follows:

```ini
[Stats]
width=18
height=18
type=-1
useAnimation=100
useTime=100
maxStack=1
scale=1
defense=16
bodySlot=-2
toolTip=Greenium armor contains certain special 'Properties'...
rare=4
setName=Greenium
value=150000
className=Item

; EXTRA
hasHands=True 
hasArms=True

[Recipe]
Amount=1
needWater=False
Items=20
Greenium Bar
Tiles=Iron Anvil
```

## Making Custom Armor PNG Files

1. Find a default armor sprite to start from (the chest piece is the most complicated, since it involves arms).
2. Once you are done editing the base sprite, you need to add arms to it. Even though the armor sprite has arms, the armor itself will not show them unless a matching arms sprite is also provided. Find the armor arms sprite matching the base armor you started from.
3. Once you have both sprites, make sure the arms sprite is named "Greenium Chainmail Arms.png" and the chest sprite is named "Greenium Chainmail Body.png". If the sprites appear too small on the inventory screen in-game, make certain that you've downloaded the image files WITHOUT extra padding around them; Terraria will scale the png file to fit within a slot.

## Giving the Armor Special Effects (Optional)

1. Create .cs files with the same base names as the items' ini files ("Greenium Helm.cs", "Greenium Chainmail.cs", and "Greenium Greaves.cs").
2. The Player Class reference lists how you can change the player. For example, the helm can provide immunity to lava by entering the following into the "Greenium Helm.cs" file:

```csharp
public static void Effects(Player player) {
	player.lavaImmune=true;
}
```

The greaves can move the player faster and provide water walking with the following:

```csharp
public static void Effects(Player player) {
	player.moveSpeed += 12;
	player.waterWalk=true;
}
```

The chainmail can provide a melee crit bonus and prevent knockback by adding the following to "Greenium Chainmail.cs":

```csharp
public static void Effects(Player player) {
	player.meleeCrit += 10;
	player.noKnockback = true;
}

public static void SetBonus(Player player) {
	player.setBonus = "Increased defense by 20";
	player.statDefense += 20;
}
```

The chest piece also provides a set bonus with the `SetBonus` function. To ensure your armor provides a set bonus, the beginning of each piece's name must be the same (e.g. "Greenium Helm", "Greenium Greaves", and "Greenium Plate Mail"), and they must all use `-2` for `headSlot`, `legSlot`, and `bodySlot`.

## See also

- [How to Make a New Armor Set (with Set Bonuses)](custom-armor-set.md)
- [How to Make an Accessory](accessory.md)
- [How to Make a Basic Item](basic-item.md)
- [Player Attributes](../reference/attributes/player-attributes.md)
