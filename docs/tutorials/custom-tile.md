# How to Make a Custom Tile

This guide will show you how to make a custom tile, which includes workbenches, ores, chests, and pretty much anything you can interact with that isn't a mob or town NPC. This tutorial is a bit more advanced than the general [basic item](basic-item.md) guide or [custom weapon](custom-weapon.md) tutorial, so be prepared. Make sure your tConfig is properly installed prior to starting this tutorial, or your items probably won't work as intended. Make sure you have set up a ModPack folder.

Create a folder called "Tile" in your ModPack folder, as well as an "Item" folder, if you haven't done either of these already.

## Making a Custom Tile

### The .ini File (Tile)

1. Go to your "Tile" folder.
2. Create a new .ini file, and name it whatever your tile will be, e.g. "Etherium Forge".
3. Open it, and write your code in:

```ini
[Stats]
id=-1
Width=3
Height=4
pick=0
axe=0
hammer=1
DropName=Etherium Forge
Lighted=False
MergeDirt=False
Cut=False
Alch=False
Shine=1150
Shine2=True
Stone=False
WaterDeath=False
LavaDeath=False
Table=False
BlockLight=True
NoSunLight=True
Dungeon=False
SolidTop=False
Solid=False
NoAttach=False
NoFail=False
FrameImportant=False
```

| Attribute | Description |
|---|---|
| id | `-1` means this tile looks for a custom .png and a custom .cs file. This should be `-1` on every custom tile. |
| Width / Height | The number of Terraria block spaces your tile takes up. This forge takes up 3 squares wide and 4 squares tall. |
| pick / axe / hammer | The requirements for breaking the tile. This particular tile won't break from a pick or axe, but can be broken by a hammer. |
| DropName | What should drop when your tile is broken. |
| Lighted | *undocumented* |
| MergeDirt | Whether your tile has been designed to blend and combine with dirt. |
| Cut | Whether the item can be cut down like a natural flower. |
| Alch | Runs checks to see if your tile meets the conditions for planting/sprouting (for flowers). |
| Shine | The amount your item glows, similar to a forge or hellforge. |
| Shine2 | Whether your item sparkles, similar to a gold chest. |
| Stone | *undocumented* |
| WaterDeath / LavaDeath | Whether your tile breaks when submerged in water or lava, respectively. |
| Table | Whether your tile should act as a table as well. |
| BlockLight | Whether your tile should prevent light from passing through it. |
| NoSunLight | Whether your tile should prevent background light from shining through. |
| Dungeon | Whether your tile counts as a dungeon tile. Also makes the tile bomb-proof. |
| SolidTop | Whether the tile has a solid surface on top of it (similar to wooden platforms). |
| Solid | Whether the tile is completely impassable or not. |
| NoAttach | Whether other items can be attached to this tile (torches, platforms on the side, etc.). |
| NoFail | Whether this tile is always broken in one hit. |
| FrameImportant | If your tile isn't animated, this should be `False`. |

### The .png File (Tile)

1. Create a .png file with the same name as your .ini file.
2. When making a tile, make sure your png file has 2x2 grid lines on it. Every 2 pixels after a 16x16 square will be stripped out in-game. For each in-game space you want your tile to take up, a 16x16 square should be used (for example, a 4-block-tall and 4-block-wide tile will end up as 16+2+16+2+16+2+16=70 pixels in both dimensions, leaving a 70x70 picture with 3 border lines going horizontal and vertical).

### The .ini File (Item)

1. If not already done, make sure you have an "Item" folder inside "ModPack" (remember: ModPack doesn't have to be the same name, but Item must be inside your mod folder).
2. Create an .ini file (doesn't have to be the same name as the files in "Tile") inside the "Item" folder.

```ini
[Stats]
width=16
height=16
type=-1
useStyle=1
useAnimation=15
useTime=10
createTileName=Etherium Forge
placeStyle=1
consumable=True
;almost always keep true, it will make sure the tile leaves your hands.
autoReuse=True
maxStack=1
useTurn=True
scale=1
value=2000000
className=Item

[Recipe]
Items=1 Wood
Amount=1
needWater=False
```

The important tags here:

- **createTileName**: the tile that will be created when the item is used.
- **placeStyle**: the frame in the .png used when placing an item down (items with a place style other than 1 would be a torch or wooden platform, for example, depending on the tiles around them).
- **consumable**: whether the item is decreased in number after a use.
- **[Recipe]**: the start of the recipe block - everything below this is recipe information.
- **Items = 1 Wood**: the current required items to create the Etherium Forge, which can be changed to suit your needs.

If you want to know more about the item.ini file, a good resource is the [Item Attributes](../reference/attributes/item-attributes.md) page.

### The .png File (Item)

1. Create a .png file with the same name as the .ini file you just made. This .png also goes in the "Item" folder. The names must match, but they don't need to match the files from the "Tile" folder.
2. The item itself does not need grid lines on it, unlike the picture you made in the "Tile" folder.
3. The item .png should be somewhere between 16 and 32 pixels in each dimension.

Now when you use your item, a tile should appear! If you want to add effects to your tile, a great next step is the [How to Create a Custom Interface for Tiles](custom-tile-interface.md) tutorial.

## Making a Custom Block

### The .ini File (Tile)

1. Go to your "Tile" folder.
2. Create a new .ini file, and name it whatever your tile will be, e.g. "Greenium".
3. Open it, and write your code in:

```ini
[Stats]
id=-1
Width=1
Height=1
pick=1
axe=0
hammer=0
DropName=Greenium Ore
Lighted=False
MergeDirt=False
Cut=False
Alch=False
Shine=1150
Shine2=True
Stone=False
WaterDeath=False
LavaDeath=False
Table=False
BlockLight=True
NoSunLight=True
Dungeon=False
SolidTop=False
Solid=True
NoAttach=False
NoFail=False
FrameImportant=False
```

### The .png File (Tile)

1. Now create a .png file with the same name as your .ini file.
2. When making a tile intended to be a block, make sure your png file has 1x1 grid lines on it. Unlike normal ores, this ore will NOT merge with dirt, so green dirt tiles don't come into play.

### The .ini File (Item)

1. If not already done, make sure you have an Item folder in your modpack folder.
2. Create an ini file (doesn't have to be the same name as your tile).

```ini
[Stats]
width=16
height=16
type=-1
useStyle=1
useAnimation=15
useTime=10
createTileName=Greenium
placeStyle=1
consumable=True
autoReuse=True
maxStack=250
useTurn=True
scale=1
value=2000000
className=Item
```

### The .png File (Item)

1. Create a .png for your item; it should be somewhere around 16x16.
2. Add a recipe to test it, or refer to the [Spawning Ores](spawning-ores.md) page for how to make ores spawn naturally in the world. This picture is what the ore will look like after being mined or dropped on the ground (not placed).

## Making the Tile a Chest

1. Follow the steps above to create a tile of some sort.
2. Inside the tile's .cs file (the one in the tile folder, not the item folder), put:

```csharp
public void PlaceTile(int x, int y) {
	while(Main.tile[x,y].frameX>0) x--;
	while(Main.tile[x,y].frameY>0) y--;
	int ID = Chest.CreateChest(x, y);
}
public void UseTile(Player player, int x, int y) {
	while(Main.tile[x,y].frameX>0) x--; // && Main.tile[x-1,y].type==type
	while(Main.tile[x,y].frameY>0) y--; // && Main.tile[x,y-1].type==type
	Main.chestText = "Chest";
	int ID= Chest.FindChest(x, y);
	Main.player[Main.myPlayer].chest = ID;
	Main.playerInventory = true;
    Main.PlaySound(12, -1, -1, 1);
    Main.player[Main.myPlayer].chestX = x;
    Main.player[Main.myPlayer].chestY = y;
}
public bool CanDestroyTile(int x, int y) {
	while(Main.tile[x,y].frameX>0) x--;
	while(Main.tile[x,y].frameY>0) y--;
	int ID= Chest.FindChest(x, y);
	if(ID==-1) return true;
	for(int i=0;i<Chest.maxItems;i++) {
		if(Main.chest[ID].item[i].type > 0) return false;
	}
	return true; //If there are no items in the chest, then let it be destroyed
}
public void KillTile(int x, int y, Player p) {
	while(Main.tile[x,y].frameX>0) x--;
	while(Main.tile[x,y].frameY>0) y--;
	Chest.DestroyChest(x, y);
}
```

- The first function (`PlaceTile`) controls what happens when the tile is placed in the world. The `while` loops correct the position, and `CreateChest` creates the chest.
- The second function (`UseTile`) controls what happens when the tile is used. The logic here mirrors what happens when a normal chest is opened.
- The third function (`CanDestroyTile`) controls when the tile can be destroyed. The first three lines find the chest, and the remaining lines check whether the chest has any items inside.
- The final function (`KillTile`) controls what happens when the tile is destroyed. The chest is removed both as a tile and from the list of chests, so the game doesn't get clogged up with chests that can't be reused. Something like a piggy bank or safe might not want this behavior.

## See also

- [How to Create a Custom Interface for Tiles](custom-tile-interface.md)
- [Wall Tutorial](wall-tutorial.md)
- [Spawning Ores](spawning-ores.md)
- [Tile Attributes](../reference/attributes/tile-attributes.md)
- [Item Attributes](../reference/attributes/item-attributes.md)
