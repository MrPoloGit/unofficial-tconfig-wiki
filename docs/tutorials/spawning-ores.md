# Spawning Ores

## Spawning a Single Custom Ore

Create a `Tile.cs` file within your Tile folder, and put this in it:

```csharp
public void ModifyWorld() 
{
    Main.statusText = "Adding My Ores..."; //feel free to tweak
    int Amount_Of_Spawns = 100+(int)(Main.maxTilesY/5); //feel free to tweak
    for(int i=0;i<Amount_Of_Spawns;i++) AddMyOres();
}
public void AddMyOres() 
{
    int LowX = 200;                     //after ocean on left edge of map
    int HighX = Main.maxTilesX-200;     //before ocean on right edge of map
    int LowY = (int)Main.worldSurface;  //where the brown background and the sky background meets
    int HighY = Main.maxTilesY-200;     //where hell and the grey background meets
    
    int X = WorldGen.genRand.Next(LowX,HighX); //don't touch
    int Y = WorldGen.genRand.Next(LowY,HighY); //don't touch

    int OreMinimumSpread = 5; //feel free to tweak
    int OreMaximumSpread = 8; //feel free to tweak

    int OreMinimumFrequency = 5; //feel free to tweak
    int OreMaximumFrequency = 8; //feel free to tweak

    int OreSpread = WorldGen.genRand.Next(OreMinimumSpread,OreMaximumSpread+1); //don't touch
    int OreFrequency = WorldGen.genRand.Next(OreMinimumFrequency,OreMaximumFrequency+1); //don't touch

    WorldGen.OreRunner(X, Y, (double)OreSpread, OreFrequency, Config.tileDefs.ID["Name of My tile"]);
}
```

Code by Yoraiz0r. A few notes:

- `Amount_Of_Spawns` is the number of times your ore will attempt to spawn.
- `LowX` is the leftmost point in the world where your tile spawns (tile-grid wise); `HighX` is the rightmost point.
- `LowY` is the highest point (closest to space); `HighY` is the lowest point (closest to Hell).
- `OreSpread` and `OreFrequency` control your ore's density and radius of spawn, per spawn (`OreSpread` is the radius, `OreFrequency` is the density).
- Lastly, the name of your tile should be added in the last line, instead of `Name of My tile`.

Some useful notes for those that want to change where the ore spawns:

- The Hell area is everything between `LowY = Main.maxTilesY-200` and `HighY = Main.maxTilesY`.
- The underground (grey background) area is everything between `LowY=(int)Main.rockLayer` and `HighY = Main.maxTilesY-200`.
- The brown background area is everything between `LowY=(int)Main.worldSurface` and `HighY = (int)Main.rockLayer`.
- The ocean is two different areas: one is `LowX=0`, `HighX=200`, and the other is `LowX=Main.maxTilesX-200`, `HighX = Main.maxTilesX`.

## Spawning Multiple Custom Ores

You can spawn just one custom ore, or try this to spawn multiple custom ores.

1. Create a `Tile.cs` file (if you haven't already, use the code above) within your Tile folder.
2. This is what it should look like. For this example, everything that had to do with "My Ores" has been changed to Titanium - use it as-is or adapt it to your needs.

```csharp
public void ModifyWorld() 
{
    Main.statusText = "Adding Titanium..."; //feel free to tweak
    int Amount_Of_Spawns = 100+(int)(Main.maxTilesY/5); //feel free to tweak
    for(int i=0;i<Amount_Of_Spawns;i++) AddTitan();
}
public void AddTitan() 
{
    int LowX = 200;                     //after ocean on left edge of map
    int HighX = Main.maxTilesX-200;     //before ocean on right edge of map
    int LowY = (int)Main.worldSurface;  //where the brown background and the sky background meets
    int HighY = Main.maxTilesY-200;     //where hell and the grey background meets
    
    int X = WorldGen.genRand.Next(LowX,HighX); //don't touch
    int Y = WorldGen.genRand.Next(LowY,HighY); //don't touch

    int OreMinimumSpread = 5; //feel free to tweak
    int OreMaximumSpread = 8; //feel free to tweak

    int OreMinimumFrequency = 5; //feel free to tweak
    int OreMaximumFrequency = 8; //feel free to tweak

    int OreSpread = WorldGen.genRand.Next(OreMinimumSpread,OreMaximumSpread+1); //don't touch
    int OreFrequency = WorldGen.genRand.Next(OreMinimumFrequency,OreMaximumFrequency+1); //don't touch

    WorldGen.OreRunner(X, Y, (double)OreSpread, OreFrequency, Config.tileDefs.ID["Titanium"]);
}
```

A few notes:

- Everywhere it says `AddTitan()`, it is completely customizable - if you wanted to make an ore called "Blubolt Ore" you could name the method `AddBB()` or `AddBlueBolt()` or whatever you like. This is what makes it possible to make multiple ores.
- `Amount_Of_Spawns` is not very sensitive. Put it somewhere between 400 and 1000 - 400 is about as rare as gold or some of the hardmode ores, and 1000 is a little too easy to find. Anything below or over this range could be frustrating, or fun, depending on what you want.
- As far as is known, `OreMaximumSpread` and `OreMinimumSpread` restrict how wide or tall the ore vein can be. With the example values of 5 and 8, you'll never find your ore spawned narrower than 5 blocks in width/height, and it can't be found wider than 8 blocks in width/height.
- Same with `OreFrequency`, but instead of width, it's how much ore can be found within the width/height restrictions. With the example values, you'd find the ore in clumps of no less than 5 and no more than 8.
- An `OreMaximumSpread` of 8 and `OreMinimumSpread` of 3, with an `OreMaximumFrequency` of 10 and `OreMinimumFrequency` of 5, will make your ore spawn in about the same proportions as copper ore. To make it rarer, size these numbers down by about 2 or 3 from the defaults in this tutorial (5 and 8).

3. Add this code after the line `for(int i=0;i<Amount_Of_Spawns;i++) AddTitanium();`:

```csharp
Main.statusText = "Adding Radium..."; //feel free to tweak
    int Amount_Of_Spawns = 100+(int)(Main.maxTilesY/5); //feel free to tweak
    for(int i=0;i<Amount_Of_Spawns;i++) AddRadium();
```

Then copy and paste the block of code starting with `public void AddTitan()` and paste it right after that whole block of code. Afterwards, change anything with the first ore's name (e.g. Titanium) to your next ore's name (e.g. Radium).

Now for the further explanation: the method name `AddTitan`/`AddRadium` is just your own custom method name - it doesn't even have to describe the ore, as long as you don't declare two separate methods with the same name. For example:

**BAD:**

```csharp
public void ModifyWorld() 
{
    Main.statusText = "Adding My First Ore..."; 
    int Amount_Of_Spawns = 100+(int)(Main.maxTilesY/5); 
    for(int i=0;i<Amount_Of_Spawns;i++) AddFirstOre();

    Main.statusText = "Adding My First Ore..."; //feel free to tweak
    int Amount_Of_Spawns = 100+(int)(Main.maxTilesY/5); //We already set the variable "Amount_Of_Spawns" in the first block of code.
    for(int i=0;i<Amount_Of_Spawns;i++) AddFirstOre();//notice how both are AddFirstOre() ?? This is bad!!!

}
public void AddFirstOre() 
{
    int LowX = 200;                     
    int HighX = Main.maxTilesX-200;    
    int LowY = (int)Main.worldSurface;  
    int HighY = Main.maxTilesY-200;    
    
    int X = WorldGen.genRand.Next(LowX,HighX); 
    int Y = WorldGen.genRand.Next(LowY,HighY); 

    int OreMinimumSpread = 5; 
    int OreMaximumSpread = 8; 

    int OreMinimumFrequency = 5; 
    int OreMaximumFrequency = 8; 

    int OreSpread = WorldGen.genRand.Next(OreMinimumSpread,OreMaximumSpread+1); 
    int OreFrequency = WorldGen.genRand.Next(OreMinimumFrequency,OreMaximumFrequency+1); 

    WorldGen.OreRunner(X, Y, (double)OreSpread, OreFrequency, Config.tileDefs.ID["First Ore"]);
}
public void AddFirstOre() 
{
    int LowX = 200;                     
    int HighX = Main.maxTilesX-200;    
    int LowY = (int)Main.worldSurface;  
    int HighY = Main.maxTilesY-200;    
    
    int X = WorldGen.genRand.Next(LowX,HighX); 
    int Y = WorldGen.genRand.Next(LowY,HighY); 

    int OreMinimumSpread = 5; 
    int OreMaximumSpread = 8; 

    int OreMinimumFrequency = 5; 
    int OreMaximumFrequency = 8; 

    int OreSpread = WorldGen.genRand.Next(OreMinimumSpread,OreMaximumSpread+1); 
    int OreFrequency = WorldGen.genRand.Next(OreMinimumFrequency,OreMaximumFrequency+1); 

    WorldGen.OreRunner(X, Y, (double)OreSpread, OreFrequency, Config.tileDefs.ID["First Ore"]);
}
public void AddMyOres() //once again, AddFirstOre() is used twice with the same kind of block of code. BAD!!!!
}

}
```

The code above declares the first ore's method twice and sets `Amount_Of_Spawns` twice, which will result in a crash/error.

**GOOD:**

```csharp
public void ModifyWorld() 
{
    Main.statusText = "Adding My First Ore..."; 
    int Amount_Of_Spawns = 100+(int)(Main.maxTilesY/5); 
    for(int i=0;i<Amount_Of_Spawns;i++) AddFirstOre();

    Main.statusText = "Adding My Second Ore..."; //feel free to tweak
    int Generate_Ore = 200+(int)(Main.maxTilesY/5); //Remember Generate_Ore could be anything you want, as long as the 2 match up.
    for(int i=0;i<Generate_Ore;i++) AddMySecondOre();//notice how they both are different?? Good!!!

}
public void AddMyFirstOre() 
{
    int LowX = 200;                     
    int HighX = Main.maxTilesX-200;    
    int LowY = (int)Main.worldSurface;  
    int HighY = Main.maxTilesY-200;    
    
    int X = WorldGen.genRand.Next(LowX,HighX); 
    int Y = WorldGen.genRand.Next(LowY,HighY); 

    int OreMinimumSpread = 5; 
    int OreMaximumSpread = 8; 

    int OreMinimumFrequency = 5; 
    int OreMaximumFrequency = 8; 

    int OreSpread = WorldGen.genRand.Next(OreMinimumSpread,OreMaximumSpread+1); 
    int OreFrequency = WorldGen.genRand.Next(OreMinimumFrequency,OreMaximumFrequency+1); 

    WorldGen.OreRunner(X, Y, (double)OreSpread, OreFrequency, Config.tileDefs.ID["First Ore"]);
}
public void AddSecondOre() //This once is different than the other. Different name = no error!!! Good!!!
{
        int LowX = 200;                     
    int HighX = Main.maxTilesX-200;    
    int LowY = (int)Main.worldSurface;  
    int HighY = Main.maxTilesY-200;    
    
    int X = WorldGen.genRand.Next(LowX,HighX); 
    int Y = WorldGen.genRand.Next(LowY,HighY); 

    int OreMinimumSpread = 5; 
    int OreMaximumSpread = 8; 

    int OreMinimumFrequency = 5; 
    int OreMaximumFrequency = 8; 

    int OreSpread = WorldGen.genRand.Next(OreMinimumSpread,OreMaximumSpread+1); 
    int OreFrequency = WorldGen.genRand.Next(OreMinimumFrequency,OreMaximumFrequency+1); 

    WorldGen.OreRunner(X, Y, (double)OreSpread, OreFrequency, Config.tileDefs.ID["Second Ore"]);
}

}
```

The key points: just remember where to tweak and where not to tweak, and remember to change "First Ore" and "Second Ore" to your corresponding ore names. To make more than two custom ores, repeat the process by copy/pasting. Don't forget to give `Amount_Of_Spawns` (or whatever you called it) a number, or you'll get an error.

Code by Yoraiz0r. Edited by Mango97.

## Other Methods

Here is a simpler way of doing this:

1. In your Tile folder, create a class called `Tile.cs`.
2. Open this file, and copy the following code:

```csharp
​public void ModifyWorld()
{
    //Sets what the world generator says is happening in game.
    Main.statusText = "Spawning My Tile...";

    //How far along and far down the area spawning can occur in should be.
    int areaWidth = (int)Main.maxTilesX;
    int areaHeight = 20;

    //What y co-ord should deposits always be below.
    int areaY = (int)Main.worldSurface;

    //How many deposits to create. (rarity)
    int numDeposits = Main.rand.Next(200, 500);

    //Create the specified number of deposits.
    for (int i = 0; i < numDeposits; i++)
    {
        //Choose a random x and y position within the area defined.
        int depositX = Main.rand.Next(20, areaWidth - 20);
        int depositY = Main.rand.Next(areaY, areaY + areaHeight);

        //Choose a random width for the deposit.
        int depositWidth = Main.rand.Next(5, 15);

        //Loop through each x(horizontal) value within the deposit.
        for (int x = depositX; x < depositX + depositWidth; x++)
        {
            //Choose random amounts of ore to go above and below the x position.
            int above = Main.rand.Next(2, 10);
            int below = Main.rand.Next(5, 10);

            //Loop through each y value and set the tile there.
            for (int y = depositY - above; y < depositY + below; y++)
            {
                //Place the ore in the calculated position.
                WorldGen.PlaceTile(x, y, Config.tileDefs.ID["My Tile"]);
            }
        }
    }
}
```

This code makes a roughly circular deposit of whatever ore you put in the "My Tile" part. A set of variables defines what area the deposits can be put in, and how many to create; then each one is made, with random width and random heights above and below.

## See also

- [How to Create a Custom World Generator](custom-world-generator.md)
- [Generating Ore During Online Play](generating-ore-online.md)
- [Making Custom Biomes](custom-biomes.md)
- [Tile Attributes](../reference/attributes/tile-attributes.md)
