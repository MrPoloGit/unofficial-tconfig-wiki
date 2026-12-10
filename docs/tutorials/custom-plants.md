# Custom Plant Creation

This is a brief tutorial on how to make a plant in tConfig that grows and can be harvested, just like Blinkroots, Dayblooms, or Waterleafs. Credit for the underlying code goes to Will Huxtable, for his videos on various tConfig projects - this page is a written version of that video tutorial.

## Setting Up the Item

This part shouldn't take you very long. Simply make a basic tile-placing item, using code like this:

```ini
[Stats]
width=16
height=16
type=-1
useStyle=1
useAnimation=15
useTime=10
createTileName=Plant
placeStyle=1
consumable=True
autoReuse=True
maxStack=250
useTurn=True
scale=1
value=0
className=Item
[Recipe]
Amount=250
needWater=False
Items=0 Wood
```

Tweak it to your preferences, and don't forget to add an image for the item - place both in the Item folder of your mod.

## Making the Tiles

To make the plant grow, once the seed is placed it creates a tile which is the first stage of the plant. It waits a certain amount of time, then the tile changes into the second phase of the plant, and finally it replaces the tile with the third stage of the plant. At that point, if it is destroyed, it will drop the item specified in the `.cs` file in the Tile folder.

```csharp
int ticks;
int ticksNeeded = 600; //10 seconds, each tick represents a frame in the game, and terraria runs at 60 frames a second!
 
public void Initialize(int x, int y){
    	tileX = x;
	tileY = y;
}
 
public void Update(){
	int x = tileX;
	int y = tileY;
	
	if(Main.tile[x, y].type == (byte)Config.tileDefs.ID["Plant"]){//Change "{Plant" to the name of your first tile!
		if(ticks == ticksNeeded){
			Main.tile[x, y].type = (byte)Config.tileDefs.ID["Plant2"];//Change "Plant2" to the name of your second tile!
			ticks = 0;
		}
		else{
			ticks++;
		}
	}
	else if(Main.tile[x, y].type == (byte)Config.tileDefs.ID["Plant2"]){//Change "Plant2" to the name of your second tile!
		if(ticks == ticksNeeded){
			Main.tile[x, y].type = (byte)Config.tileDefs.ID["Plant3"];//Change "Plant3" to the name of your third tile!
			ticks = 0;
		}
		else{
			ticks++;
		}
	}
}
 
public static void KillTile(int x, int y, Player player){
	if(Main.tile[x, y].type == (byte)Config.tileDefs.ID["Plant3"]){//Change "Plant3" to the name of your third tile!
		Item.NewItem(x * 16, y * 16 - 10, 16, 16, (int)Config.itemDefs.byName["Plant Seed"].type);//Replace 'Plant Seed' with whatever you want to be harvested from your plant once it is fully grown.
	}
}
 
//Just some saving stuff
public void Load(BinaryReader R){
	ticks = R.ReadInt32();
	ticksNeeded = R.ReadInt32();
}
public void Save(BinaryWriter W){
	W.Write(ticks);
	W.Write(ticksNeeded);
}
```

Now, we will use this same `.cs` file for all three of the plant tiles. To do this, use a code like this for the `.ini` files of all three plant stages, Plant1, Plant2, and Plant3:

```ini
[Stats]
id=-1 
Width=1
Height=1
pick=1
axe=0
hammer=0
Lighted=False
MergeDirt=False
Cut=False
Alch=False
Shine=0
Shine2=True
Stone=False
WaterDeath=False
LavaDeath=False
Table=False
BlockLight=False
NoSunLight=False
Dungeon=False
SolidTop=False
Solid=False
NoAttach=False
NoFail=True
FrameImportant=True
special=true
code=Plant
```

This is probably the way you want your plant: not a solid block, not a table, doesn't emit light, etc. But if you do want to tweak the code, make sure not to delete the last line, `code=Plant`. That line tells the Plant2 and Plant3 tiles to all use the `Plant.cs` file. If you change the name of the plant tiles, you must change `code=Plant` to whatever the `.cs` file containing the code above is called.

So now you should have: an item that places the "Plant" tile (the seed), pictures of the three stages of the plant (16x16 pixels), their `.ini` files (which should probably be the same, just with different names), and lastly the `.cs` file, placed in the Tile folder. Make sure that if you changed the names of the plant tiles, you also changed their names in the `.cs` file and the seed item's `.ini`.

If you want a better understanding of how all this code works, Will Huxtable's tConfig video tutorials go over some really cool stuff and are well worth watching.

## See also

- [How to Make a Custom Tile](custom-tile.md)
- [Making Custom Biomes](custom-biomes.md)
- [Tile Attributes](../reference/attributes/tile-attributes.md)
- [How to Make a Basic Item](basic-item.md)
