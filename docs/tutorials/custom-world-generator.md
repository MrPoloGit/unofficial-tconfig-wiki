# How to Create a Custom World Generator

This tutorial will show you how to create a custom World Generator. Note that it is still under construction and more sections will be added. So why would you want to create a custom World Generator? There could be multiple reasons:

- Perhaps you want to create a total conversion of Terraria, and therefore don't want original Terraria tiles generating in your world.
- You want to remove an entire biome from the game (e.g. The Corruption, or The Jungle).
- You want to create your own landscape.

Note: it is very hard to modify the original land generator, as it is a huge piece of code and isn't documented well; writing a new one would likely be a lot easier and less time consuming.

## Requirements

- At least a basic understanding of C# programming or a comparable programming language. Advanced knowledge is recommended.
- A basic understanding of how the Terraria world works (Terraria World Basics).
- tConfig must be installed correctly. See the [Install Guide](../getting-started/install-guide.md) if you have problems.
- You need at least tConfig v0.23.0. Always download the newest version available.

## Preparations

Before you can start writing your own world generator, you have to create a folder named "Global" in your mod folder, if you haven't done that already. In the "Global" folder, save a new, empty file named `World.cs` (unless it already exists, in which case just edit it). This file will include all of our code, and we're only working with this file for the whole tutorial.

## How to Create a Blank Map

Remember that all our code will be saved in `Global\World.cs`. The function `GenerateWorld()` is called instead of the normal world generation function. Insert this code into our file:

```csharp
   public void GenerateWorld()
   {
      
   }
```

We want to insert all our generation code between the brackets. First we have to set where the rock layer and the surface layer start:

```csharp
   public void GenerateWorld()
   {
      Main.worldSurface = (int)(Main.maxTilesY * 0.3 * WorldGen.genRand.Next(90, 110) * 0.01);
      Main.rockLayer = (int)(Main.worldSurface + Main.maxTilesY * 0.2 * WorldGen.genRand.Next(90, 110) * 0.007);
   }
```

This is somewhat similar to the way the rock layer and surface layer are calculated in the original Terraria. `WorldGen.genRand` is a "randomizer" - it is able to calculate random non-negative numbers. If you call it by writing `WorldGen.genRand.Next()`, it will return an integer. There are multiple ways to make it calculate the randomized number. If you put a single integer into the brackets, it will return a number smaller than the one you put in. If you put two numbers into it (like in the example above), it will return a number between the two, but never as high as the highest number.

For the surface layer, it multiplies the height of the map by 0.3 (30% of the height), and after that multiplies it by a random number that can vary from 0.90 to 1.09 (90% to 109%). The start of the rock layer is calculated this way: first it takes 20% of the map height (`Main.maxTilesY * 0.2`), then multiplies it by a random number that can vary from 0.63 to 0.76 (63% to 76%), and at the end adds the start coordinates of the surface layer to it (multiplication and division first, then addition and subtraction). This makes sure the rock layer always starts under the surface layer.

Note: this calculation is not necessary, but it adds a good element of randomness. You can set the start of the surface layer or rock layer to any number you want, but you have to set it, otherwise it will be zero or will have the same value as the last world you played in. Cave worlds are also possible - just set the surface layer and rock layer to zero.

Now that we're done with that, we want to set up the spawn position, because otherwise it will be `[0, 0]` (and therefore crash the game) or will be adopted from the last world you played in. The code for setting the start position is pretty simple:

```csharp
   Main.spawnTileX = (int)(Main.maxTilesX / 2);
   Main.spawnTileY = (int)(Main.worldSurface - 16);
```

This sets your start position to the middle of the map, and a bit above the start of the surface layer. Since our map will be empty, it doesn't matter much yet.

Afterwards, we will generate "empty" tiles with the following code:

```csharp
   for (int i = 0; i < Main.maxTilesX; i++)
   {
      for (int j = 0; j < Main.maxTilesY; j++)
      {
         // <--- This probably isn't necessary but will prevent crashes.
         if(Main.tile[i, j] == null) 
         { 
            Main.tile[i, j] = new Tile(); 
         }
         /// --->
         Main.tile[i, j].active = false;
         Main.tile[i, j].liquid = 0;
         Main.tile[i, j].type = 0;
         Main.tile[i, j].frameX = -1;
         Main.tile[i, j].frameY = -1;
         Main.tile[i, j].wall = 0;
      }
   }
```

This code starts with two nested for-loops to fill the tile array with empty values. An empty tile isn't active (`Main.tile[i, j].active = false`), has no liquid (`Main.tile[i, j].liquid = 0`), and has no walls (`Main.tile[i, j].wall = 0`). We set the type, frameX, and frameY to initial values, just to make sure everything is empty as it should be.

Now we would be able to generate a map, but we would surely fall to our death if we tried to play. So we're going to replace a bit of the code with this little piece, in the for-loop, to create a so-called "flat world":

```csharp
   if(j >= Main.worldSurface - 3) 
   { 
      Main.tile[i, j].active = true;
      if(j >= Main.worldSurface - 2 && j <= Main.worldSurface + 1)
      {
         Main.tile[i, j].wall = 2;
      }
   }
   else
   {
      Main.tile[i, j].active = false;
      Main.tile[i, j].wall = 0;
   }
```

It checks if `j` (the current Y position of the tile we want to place) is bigger than or equal to (under or at the same height as) the surface layer position minus three - if so, it sets the current tile to active. This creates layers of tiles (dirt) starting at the surface layer position minus three. After that, it checks if `j` is bigger than or equal to the surface layer minus two, and smaller than or equal to the surface layer plus one - if that's true, it sets dirt walls. The code produces 4 layers of dirt walls ranging from the start of the surface layer minus two, to the start of the surface layer plus one (one tile under the start of the surface layer).

Our final code will look like this:

```csharp
   public void GenerateWorld()
   {
      Main.worldSurface = (int)(Main.maxTilesY * 0.3 * WorldGen.genRand.Next(90, 110) * 0.01);
      Main.rockLayer = (int)(Main.worldSurface + Main.maxTilesY * 0.2 * WorldGen.genRand.Next(90, 110) * 0.007);
      Main.spawnTileX = (int)(Main.maxTilesX / 2);
      Main.spawnTileY = (int)(Main.worldSurface - 16);
      for (int i = 0; i < Main.maxTilesX; i++)
      {
         for (int j = 0; j < Main.maxTilesY; j++)
         {
            // <--- This probably isn't necessary but will prevent crashes.
            if(Main.tile[i, j] == null) 
            { 
               Main.tile[i, j] = new Tile(); 
            }
            /// --->
            if(j >= Main.worldSurface - 3) 
            { 
               Main.tile[i, j].active = true;
               if(j >= Main.worldSurface - 2 && j <= Main.worldSurface + 1)
               {
                  Main.tile[i, j].wall = 2;
               }
            }
            else
            {
               Main.tile[i, j].active = false;
               Main.tile[i, j].wall = 0;
            }
            Main.tile[i, j].liquid = 0;
            Main.tile[i, j].type = 0;
            Main.tile[i, j].frameX = -1;
            Main.tile[i, j].frameY = -1;
         }
      }
   }
```

You may now run the ModPack Builder and run a test! Go experiment with it, if you like. For quick testing, leave your favorite source code editor (or text editor) open and edit the code, run Terraria and the ModPack Builder. To test, save your code, run the (still open) ModPack Builder and build your mod, then go into Terraria and reload your mod - go into the tConfig Settings menu, set your mod to "off" and then "on", and click "Reload Mods".

For example, you could spawn stone instead of dirt - just set the type to one instead of zero. If you want grass, insert the following code into the for-loop, just before it closes:

```csharp
   WorldGen.SpreadGrass(i, (int)(Main.worldSurface - 3), 0, 2, false);
```

## How to Create a Surface

Alright, this is where things become much harder, so some experience with programming is assumed. Now we want to create a more natural surface with hills, plains, mountains, and so on. Before we start, we have to settle some things:

The underground of the map we are going to generate will be almost entirely filled with stone, and the surface will be divided into sections. Each section has a specific type and width:

- Type 0 will be flat land, with small variation only.
- Type 1 will be a small increase of the height.
- Type 2 will be a small decrease of the height.
- Type 3 will be a big increase of the height.
- Type 4 will be a big decrease of the height.

Note that this is what the original world generator does too.

Remember that we need the `GenerateWorld()` function, and that deeper tiles are at a "bigger" position in the tiles array.

```csharp
   public void GenerateWorld()
   {
      int SectionType = 0;
      int SectionWidth = 0;
      double SectionHeight = (double)Main.maxTilesY * 0.3;
      SectionHeight *= (double)WorldGen.genRand.Next(90, 110) * 0.005;
      double rockLayer = SectionHeight + (double)Main.maxTilesY * 0.2;
      rockLayer *= (double)WorldGen.genRand.Next(90, 110) * 0.01;
      double worldSurfaceL = SectionHeight;
      double rockLayerL = rockLayer;
```

First it initializes `SectionType` and `SectionWidth`, setting both to zero. For `SectionHeight`, which will be the height of the first section, it takes 30% of the map height and then multiplies it by a value that can range from 0.45 to 0.54 (45% to 54%) for randomization. To make sure the rock layer starts under the surface, it takes the height of the section, adds another 20% of the map height to it, and then randomizes again (90% to 109% this time). On a small map, this will make the height of the surface section range from 162 to 194, and the rock layer range from 378 to 456 in Y position. We also want to know the deepest Y position of the world surface, and the deepest Y position where the rock layer starts - used later to calculate the start of the rock layer and world surface for the map.

```csharp
      for (int i = 0; i < Main.maxTilesX; i++)
      {

         if (SectionHeight > worldSurfaceL)
         {
            worldSurfaceL = SectionHeight;
         }
         if (rockLayer > rockLayerL)
         {
            rockLayerL = rockLayer;
         }

         if (SectionWidth <= 0)
         {
            SectionType = WorldGen.genRand.Next(0, 5);
            SectionWidth = WorldGen.genRand.Next(5, 40);
            if (SectionType == 0)
            {
               SectionWidth *= (int)((double)WorldGen.genRand.Next(5, 30) * 0.2);
            }
         }
         SectionWidth--;
```

Now we start a for-loop to create the tiles from the left border to the right border of the map, and track the deepest points reached so far. The variable `SectionWidth` is not only the width of the section, but also a counter - every time we set up a vertical line of blocks, `SectionWidth` is reduced, since we're finished with that line. If `SectionWidth` reaches zero, we set up a new section with a width ranging from 5 to 39, and a type ranging from 0 to 4. If the section is a flat section, its size may increase almost sixfold - it will never be reduced, though, since `5 * 0.2` is 1 and `29 * 0.2` is 5.8. This makes flat sections bigger.

```csharp
         if (SectionType == 0) // small variation only
         {
            while (WorldGen.genRand.Next(0, 7) == 0)
            {
               SectionHeight += (double)WorldGen.genRand.Next(-1, 2);
            }
         }
         else if (SectionType == 1) // generally decrease (higher ground)
         {
            while (WorldGen.genRand.Next(0, 4) == 0)
            {
               SectionHeight -= 1.0;
            }
            while (WorldGen.genRand.Next(0, 10) == 0)
            {
               SectionHeight += 1.0;
            }
         }
         else if (SectionType == 2) // generally increase (lower ground)
         {
            while (WorldGen.genRand.Next(0, 4) == 0)
            {
               SectionHeight += 1.0;
            }
            while (WorldGen.genRand.Next(0, 10) == 0)
            {
               SectionHeight -= 1.0;
            }
         }
         else if (SectionType == 3) // steep decrease (much higher ground)
         {
            while (WorldGen.genRand.Next(0, 2) == 0)
            {
               SectionHeight -= 1.0;
            }
            while (WorldGen.genRand.Next(0, 6) == 0)
            {
               SectionHeight += 1.0;
            }
         }
         else if (SectionType == 4) // steep increase (much lower ground)
         {
            while (WorldGen.genRand.Next(0, 2) == 0)
            {
               SectionHeight += 1.0;
            }
            while (WorldGen.genRand.Next(0, 5) == 0)
            {
               SectionHeight -= 1.0;
            }
         }
```

This section is a bit tricky. We use `WorldGen.genRand.Next()` to generate a number ranging from 0 up to another number - if the returned number is zero, we increase or decrease the section. Note that `while` is used instead of `if`: if `WorldGen.genRand.Next()` returns 0 multiple times, the section is increased or decreased multiple times as well. A good example is `SectionType` 4: it checks if the randomizer's value is zero, and if so increases the number, making it deeper. It's equal to "in 1 of 2 cases increase `SectionHeight` by 1.0", so the chance of this happening once is 50%, twice is 25% (50% * 50%), three times is 12.5%, etc. So it's likely this happens more than once. For Type 0, it's much less likely - only 1 in 7 cases will it increase or decrease by 1.0 (about 14%), and the same thing happening twice is only about 2%.

```csharp
         if (SectionHeight < (double)Main.maxTilesY * 0.17)
         {
            SectionHeight = (double)Main.maxTilesY * 0.17;
            SectionWidth = 0;
         }
         else if (SectionHeight > (double)Main.maxTilesY * 0.3)
         {
            SectionHeight = (double)Main.maxTilesY * 0.3;
            SectionWidth = 0;
         }
```

This sets the maximum and minimum values of `SectionHeight` - on a small map, the deepest it can go is 360 and the highest is 204 in Y position. Also, if the maximum or minimum is reached, `SectionWidth` is set to zero, which makes `SectionHeight` return to normal soon after.

```csharp
         if ((i < 275 || i > Main.maxTilesX - 275) && SectionHeight > (double)Main.maxTilesY * 0.25)
         {
            SectionHeight = (double)Main.maxTilesY * 0.25;
            SectionWidth = 1;
         }
```

This controls the height at the map edges - on a small map it will be around 300, which is relatively deep.

```csharp
         while (WorldGen.genRand.Next(0, 3) == 0)
         {
            rockLayer += (double)WorldGen.genRand.Next(-2, 3);
         }
         if (rockLayer < SectionHeight + (double)Main.maxTilesY * 0.05)
         {
            rockLayer += 1.0;
         }
         if (rockLayer > SectionHeight + (double)Main.maxTilesY * 0.35)
         {
            rockLayer -= 1.0;
         }
```

This controls the rock layer a bit: in 1 of 3 cases it may increase or decrease, ranging from -2 to 2. If it gets too near to `SectionHeight` (60 blocks away on a small world), it increases; if it goes too far away (420 blocks on a small world), it decreases. Now we can set up the actual blocks:

```csharp
         for (int j = 0; j < Main.maxTilesY; j++)
         {
            if ((double)j < SectionHeight)
            {
               Main.tile[i, j].active = false;
               Main.tile[i, j].frameX = -1;
               Main.tile[i, j].frameY = -1;
            }
            else if ((double)j < rockLayer)
            {
               Main.tile[i, j].active = true;
               Main.tile[i, j].type = 0;
               Main.tile[i, j].frameX = -1;
               Main.tile[i, j].frameY = -1;
            }
            else
            {
               Main.tile[i, j].active = true;
               Main.tile[i, j].type = 1;
               Main.tile[i, j].frameX = -1;
               Main.tile[i, j].frameY = -1;
            }
         }
      }
```

We set up a line of blocks from the top to the bottom of the map. `j` is the current Y position we're working with - if it's above `SectionHeight`, the block is air; if it's below the rock layer, the block is stone; everything else is normal dirt.

```csharp
      Main.worldSurface = worldSurfaceL + 25.0;
      Main.rockLayer = Main.worldSurface + (double)((int)((rockLayerL - Main.worldSurface) / 6.0) * 6);
      
      int spawnTileX = Main.maxTilesX / 2 + WorldGen.genRand.Next(-5, 6);
      for (int spawnTileY = 0; spawnTileY < Main.maxTilesY; spawnTileY++)
      {
         if (Main.tile[spawnTileX, spawnTileY].active)
         {
            Main.spawnTileX = spawnTileX;
            Main.spawnTileY = spawnTileY;
            break;
         }
      }
```

`worldSurface` is 25 blocks below the lowest point of the surface. `rockLayer` starts at `worldSurface` plus the deepest point where the rock layer starts, minus `worldSurface`. These slightly odd calculations exist to cut off the post-decimal positions of the number, otherwise we might run into trouble. For the spawn point, it will be at the middle of the map, plus or minus 5, and on the surface of the map. Here is the full code:

```csharp
   public void GenerateWorld()
   {
      int SectionType = 0;
      int SectionWidth = 0;
      double SectionHeight = (double)Main.maxTilesY * 0.3;
      SectionHeight *= (double)WorldGen.genRand.Next(90, 110) * 0.005;
      double rockLayer = SectionHeight + (double)Main.maxTilesY * 0.2;
      rockLayer *= (double)WorldGen.genRand.Next(90, 110) * 0.01;
      double worldSurfaceL = SectionHeight;
      double rockLayerL = rockLayer;

      for (int i = 0; i < Main.maxTilesX; i++)
      {

         if (SectionHeight > worldSurfaceL)
         {
            worldSurfaceL = SectionHeight; // the deepest the surface goes down
         }
         if (rockLayer > rockLayerL)
         {
            rockLayerL = rockLayer;  // the lowest the rocklayer starts
         }

// when the section runs out, make a new section. 
         if (SectionWidth <= 0)
         {
            SectionType = WorldGen.genRand.Next(0, 5);
            SectionWidth = WorldGen.genRand.Next(5, 40);
            if (SectionType == 0)
            {
               SectionWidth *= (int)((double)WorldGen.genRand.Next(5, 30) * 0.2);
            }
         }
         SectionWidth--;
// end section width assesment, begin section height assessment

         if (SectionType == 0) // small variation only
         {
            while (WorldGen.genRand.Next(0, 7) == 0)
            {
               SectionHeight += (double)WorldGen.genRand.Next(-1, 2);
            }
         }
         else if (SectionType == 1) // generally decrease (higher ground)
         {
            while (WorldGen.genRand.Next(0, 4) == 0)
            {
               SectionHeight -= 1.0;
            }
            while (WorldGen.genRand.Next(0, 10) == 0)
            {
               SectionHeight += 1.0;
            }
         }
         else if (SectionType == 2) // generally increase (lower ground)
         {
            while (WorldGen.genRand.Next(0, 4) == 0)
            {
               SectionHeight += 1.0;
            }
            while (WorldGen.genRand.Next(0, 10) == 0)
            {
               SectionHeight -= 1.0;
            }
         }
         else if (SectionType == 3) // steep decrease (much higher ground)
         {
            while (WorldGen.genRand.Next(0, 2) == 0)
            {
               SectionHeight -= 1.0;
            }
            while (WorldGen.genRand.Next(0, 6) == 0)
            {
               SectionHeight += 1.0;
            }
         }
         else if (SectionType == 4) // steep increase (much lower ground)
         {
            while (WorldGen.genRand.Next(0, 2) == 0)
            {
               SectionHeight += 1.0;
            }
            while (WorldGen.genRand.Next(0, 5) == 0)
            {
               SectionHeight -= 1.0;
            }
         }

// if the section is too high or low, put the height at the bound and stop the section. 
         if (SectionHeight < (double)Main.maxTilesY * 0.17)
         {
            SectionHeight = (double)Main.maxTilesY * 0.17;
            SectionWidth = 0;
         }
         else if (SectionHeight > (double)Main.maxTilesY * 0.3)
         {
            SectionHeight = (double)Main.maxTilesY * 0.3;
            SectionWidth = 0;
         }

// control height at the sides of the world
         if ((i < 275 || i > Main.maxTilesX - 275) && SectionHeight > (double)Main.maxTilesY * 0.25)
         {
            SectionHeight = (double)Main.maxTilesY * 0.25;
            SectionWidth = 1;
         }

// push rocklayer down to between .05-.35maxY below the surface
         while (WorldGen.genRand.Next(0, 3) == 0)
         {
            rockLayer += (double)WorldGen.genRand.Next(-2, 3);
         }
         if (rockLayer < SectionHeight + (double)Main.maxTilesY * 0.05)
         {
            rockLayer += 1.0;
         }
         if (rockLayer > SectionHeight + (double)Main.maxTilesY * 0.35)
         {
            rockLayer -= 1.0;
         }

// make empty tiles down to SectionHeight, dirt down to rockLayer, stone below that
         for (int j = 0; j < Main.maxTilesY; j++)
         {
            if ((double)j < SectionHeight)
            {
               Main.tile[i, j].active = false;
               Main.tile[i, j].frameX = -1;
               Main.tile[i, j].frameY = -1;
            }
            else if ((double)j < rockLayer)
            {
               Main.tile[i, j].active = true;
               Main.tile[i, j].type = 0;
               Main.tile[i, j].frameX = -1;
               Main.tile[i, j].frameY = -1;
            }
            else
            {
               Main.tile[i, j].active = true;
               Main.tile[i, j].type = 1;
               Main.tile[i, j].frameX = -1;
               Main.tile[i, j].frameY = -1;
            }
         }
      }

// now that the surface is made, set some values for levels. 
      Main.worldSurface = worldSurfaceL + 25.0;
      Main.rockLayer = Main.worldSurface + (double)((int)((rockLayerL - Main.worldSurface) / 6.0) * 6);
      
      int spawnTileX = Main.maxTilesX / 2 + WorldGen.genRand.Next(-5, 6);
      for (int spawnTileY = 0; spawnTileY < Main.maxTilesY; spawnTileY++)
      {
         if (Main.tile[spawnTileX, spawnTileY].active)
         {
            Main.spawnTileX = spawnTileX;
            Main.spawnTileY = spawnTileY;
            break;
         }
      }
   }
```

Now we're done - enjoy your generated map, and don't hesitate to experiment with this piece of code! Also, if you want grass now, here is the code:

```csharp
// spawn grass on the surface
      for (int i = 0; i < Main.maxTilesX; i++)
      {
         for (int j = 0; j < Main.maxTilesY; j++)
         {
            if (Main.tile[i, j].active)
            {
               try
               {
                  WorldGen.grassSpread = 0;
                  WorldGen.SpreadGrass(i, j, 0, 2, true);
               }
               catch
               {
                  WorldGen.grassSpread = 0;
                  WorldGen.SpreadGrass(i, j, 0, 2, false);
               }
            }
         }
      }
```

## See also

- [Spawning Ores](spawning-ores.md)
- [Generating Ore During Online Play](generating-ore-online.md)
- [Making Custom Biomes](custom-biomes.md)
- [Install Guide](../getting-started/install-guide.md)
