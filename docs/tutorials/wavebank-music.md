# How to Add Wavebank Music

This tutorial will go over how to use `SoundHandler`'s wavebank handling to have music played from wavebanks for custom biomes or NPCs/bosses.

## Getting the Wavebank

First things first, you need to make your wavebank. This is the harder part of this tutorial and is rather long. To make wavebanks, you use XACT, a program designed to make wavebanks. XACT is included with the DirectX Software Development Kit.

XACT is located wherever you installed the DSDK (for Windows users, it is usually located in `C:\Program Files (x86)\Microsoft XNA\XNA Game Studio\v4.0\Tools\` - the `v4.0` can change depending on your XNA version).

Once you have found XACT, run it, then:

1. Go to **File -> New Project** and name it whatever you like (e.g. `Biome.xap`). Save it wherever you like.
2. Right-click on **Wave Banks** and choose **New Wave Bank**. In the "General" box in the bottom-left corner, change the **Name** property to whatever you named the project.
3. Right-click on the big white space to the right and choose **Insert Wave File(s)**. Choose all of the `.wav` files you wish to add to the wavebank.
4. Right-click on **Sound Banks** and choose **New Sound Bank**. As before, change the **Name** property in the General box to your project name.
5. Click on the name of your `.wav` file in the Wave Bank menu and drag it to the **Cue Name** list in the Sound Bank menu. If done correctly, the `.wav` name in the Wave Bank menu should turn green, and it should also show up in the Sound Bank menu. (You might need to move the windows around to drag it to the Cue Name menu.)

You now have a basic wavebank! There's still some work before it's ready to use, however:

6. Right-click on **Compression Presets** and choose **New Compression Preset**. Compression presets compress the `.wav` files into manageable sizes - you don't have to name this preset, and the defaults in the General box work well enough.
7. Click on the wave bank you made (under the Wave Bank tab). In the General box, find the **Compression Preset** drop-down and choose the preset you just made.
8. Right-click on **Cue Instance** and choose **New Cue Instance Variable**. Close the Variable Settings popup - you'll edit it in the General box instead. Name the variable `Volume`. This variable is very important: without it, your music will not fade in or out properly when played in-game. Change the **Variable Range** from whatever it is to `-96` and `6`.
9. Now we need to implement this variable using RPC Presets. Right-click on **RPC Presets** and choose **New RPC Preset**. In the new window, click the **Variable** drop-down and choose `Volume`. Go to the **Object** list and choose `Sound`, and in the **Parameter** drop-down choose `Volume`. The black box below should turn into a graph - on the bottom-right you should see two points. Change both points so they go from `-96` to `-96` and `6` to `6` instead of whatever range they default to.
10. Close that window, then right-click on the preset you just made and choose **Attach/Deattach Sound(s)...**. In the screen that follows, select all the sounds on the left and click **attach >**. When all sounds are attached, click **OK**.

Congratulations, you've made a wavebank that is compatible with tConfig! The final step is to compile it: on the hotbar under the file bar, click the icon farthest to the right (it looks like a pyramid of blocks with a wave over it). This will compile the project. When asked if you want a report, keep it as "none" and click **Finish**. It will compile everything into the files you need.

When it finishes, go to where your project was saved. There should be two new folders, `Win` and `Xbox` - you can ignore `Xbox`, since we're only interested in what's in `Win`. Open the `Win` folder.

You should have three files: an `.xgs`, an `.xsb`, and an `.xwb`. If done right, all three should be named the same. If they aren't, go back and repeat some steps, or it will not work!

Now go to your mod's folder and add a `Music` folder, and put the three files in that folder. For example, if your mod is called `WavebankMusic`, they would go in `ModPacks/WavebankMusic/Music/`.

## Calling the Wavebank for Your Biome

Now that the wavebank is made and properly installed, we can implement it in our biome. Add this to `Global/Generic.cs`:

```csharp
public void OnLoad()
{
     string modName = "WavebankMusic"; // name of your mod

     int tileCount = 10; // How many tiles must be on screen for the biome to take effect.

     // the first List<int> is tiles in your biome. For testing I used 0 (dirt) and 1 (stone).
     Biome b = new Biome("TestBiome", new List<int>(){ 0, 1, Config.tileDefs.ID["CustomTile"] }, new List<int>(){ }, tileCount); // change "TestBiome" to the name of your biome.

     b.biomeMusicPriority = Biome.MusicPriority.Med; // the priority for the music. None = no music, Low = override little, Med = normal biome, High = meteor-like biome.

     b.GetMusic = () =>
     {
          return new SoundHandler.MusicCustomBank("BiomeMusic", modName); // my .wav file was named BiomeMusic, put your .wav file's name here.
     };

     b.AddToGame();
}
```

That's all! Compile your mod and test if the music plays when near your tiles.

## Calling the Wavebank for Your NPC/Boss

This is fairly simple - all you need to do is add this short line to your NPC's `.ini` file:

```ini
musicName=NPCMusic ; name of the .wav in your wavebank
```

Once that's done, compile and test if the music plays when the NPC is spawned.

## See also

- [How to Use Custom Sounds](custom-sounds.md)
- [List of Music](../reference/lists/music.md)
- [Making Custom Biomes](custom-biomes.md)
