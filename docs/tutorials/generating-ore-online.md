# Generating Ore During Online Play

## Introduction

This tutorial assumes you already have knowledge of how to create a [custom ore](spawning-ores.md) and how to create [usable items](item-use-scripting.md). If you don't, read up on those subjects first.

Note: for the purposes of this tutorial, we'll refer to the spawner item as "Spawner" and the custom ore/tile as "Platinum".

Files you'll need ahead of time:

- A custom tile (`Tile/Platinum.ini` and `Tile/Platinum.png`)
- A custom ore item for the tile (`Item/Platinum Ore.ini` and `Item/Platinum Ore.png`)
- A custom spawner item (`Spawner.png`)

Files we'll be creating (in order of creation):

- `Item/Spawner.ini`
- `Global/GameMode.cs`
- `Global/OreHandler.cs`
- `Global/World.cs`
- `Item/Spawner.cs`

## Let's Start!

### Step 1: Create an Item/Tile

Create an ini and a png for the spawner item in `Item/Spawner.ini` (or whatever you want to call it). It's recommended to make it a consumable item, since you don't want people spawning infinite amounts of ore! Here's an example `.ini` file for a spawning item:

```ini
[Stats]
width=20
height=20
type=-1
useAnimation=20
useTime=20
toolTip='Brings platinum to the world'
maxStack=1
scale=1.0
rare=4
value=50000
consumable=true
useStyle=4
```

You should also have a tile already set up that you want to use for this - in this example, "Platinum". Here's an example `.ini` file for the tile:

```ini
[Stats]
id=-1
Width=1
Height=1
pick=0.25
axe=0
hammer=0
DropName=Platinum Ore
minPick=100
Lighted=True
hitSound=21
hitSoundList=21
MergeDirt=False
Cut=False
Alch=False
Shine=120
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

This ore has a minimum pick requirement of 100 power (Hellstone), and a pick modifier of 0.25, meaning a Hellstone pick will take four hits to break it. You don't need `Lighted=True`, but adding particle effects/light via the `AddLight` method is a nice touch for ores. Also note the `hitSoundList=21`, even though it really should be `1` - this is because of a bug in tConfig multiplayer that takes the soundList ID as the sound ID. Offline, `hitSoundList=1` will work just fine.

You'll also need a `Platinum Ore.ini` and `Platinum Ore.png` - see [Spawning Ores](spawning-ores.md) if you don't know how to create these.

Before we code the `.cs` file for the spawning item, we need to set up some NetMessage codes in our mod. Since we want this mod to have separate code for online and offline play, we have to create a few custom classes for the mod to use to transfer information back and forth.

### Step 2: Set Up the Basic Client Mod Class

First, we need to set up an "interface" (not the tConfig definition of one - the coding definition): a class that contains methods with no bodies, which C# refers to as `virtual` methods. Think of this class as a template for which methods have to be handled by the server. It goes in `Global/GameMode.cs`:

```csharp
public class GameMode
{
    public virtual void Initialize()
    {
        //
    }
    public virtual void NetReceive(int msg, BinaryReader reader)
    {
        //
    }
    public virtual void NetSend(int msg, BinaryWriter writer)
    {
        //
    }
}
```

This tells the program that any class which inherits from this class will require these methods, or it will fail to compile.

### Step 3: Create the 'Thinking' Class

Next we need to set up the class that will do the brunt of the work. This class will inherit from `GameMode`, which helps structure it. We'll call this one `Global/OreHandler.cs`.

```csharp
public class OreHandler : GameMode
{
```

The colon tells the compiler that we'll be inheriting from a "superclass", which is `GameMode`. Next, we create some constants representing the different message codes we'll be using, and a variable to store the needed information (in this case, the mod index):

```csharp
public class OreHandler : GameMode
{
    const int USE_SPAWNER_ITEM = 1; //Client sends this to server
    const int SPAWNER_SUCCESS = 2; //Server sends this as a response
    public int modIndex;
```

Constants are named in all caps, as a reminder that they can't be changed. We'll need a method to set up the variables in this class - call it `Initialize`:

```csharp
    public override void Initialize(int modIndex)
    {
        this.modIndex = modIndex;
    }
```

The `override` keyword tells the compiler that we're using this method to replace the empty one in the superclass `GameMode.cs`. Now we'll set up a method the server uses to create the ore in the world - this code is directly taken from [Spawning Ores](spawning-ores.md):

```csharp
   public static void AddPlatinum()
   {
       int LowX = 0;
       int HighX = Main.maxTilesX;
       int LowY = (int)Main.rockLayer;
       int HighY = Main.maxTilesY - 200;
       int X = Main.rand.Next(LowX, HighX); //don't touch
       int Y = Main.rand.Next(LowY, HighY); //don't touch
       int OreMinimumSpread = 2; //feel free to tweak
       int OreMaximumSpread = 6; //feel free to tweak
       int OreMinimumFrequency = 5; //feel free to tweak
       int OreMaximumFrequency = 9; //feel free to tweak
       double OreSpread = (double)WorldGen.genRand.Next(OreMinimumSpread, OreMaximumSpread + 1); //don't touch
       int OreFrequency = WorldGen.genRand.Next(OreMinimumFrequency, OreMaximumFrequency + 1); //don't touch
       WorldGen.OreRunner(X, Y, OreSpread, OreFrequency, Config.tileDefs.ID["Platinum"]);
   }
```

You can mess with `LowX`, `HighX`, `LowY`, `HighY`, `OreMinimumSpread`, `OreMaximumSpread`, `OreMinimumFrequency`, and `OreMaximumFrequency` to your heart's content, but don't set them too insanely high, or you'll get some laggy behavior when the item is used.

Next, the fun part: we'll create the `NetSend` and `NetReceive` methods for the server, which handle the online-ness of this bit of code:

```csharp
   public override void NetSend(int msg, BinaryWriter writer)
   {
       if (msg == USE_SPAWNER_ITEM)
       { 
           writer.Write((byte)Main.myPlayer);
       }
   }
   public override void NetReceive(int msg, BinaryReader reader)
   {
       if (msg == USE_SPAWNER_ITEM)
       {
           //this message will only be received by the server
           int playerID = (int)reader.ReadByte();
           for (int i = 0; i < 60; i++) AddPlatinum();
           //now we'll send one back to the clients to indicate this has happened
           NetMessage.SendModData(modIndex, SPAWNER_SUCCESS);
           NetMessage.SendData(25, -1, -1, Main.player[playerID].name + " has used a Platinum Spawner!", 255, 175f, 75f, 255f, 0);
       }
       else if (msg == SPAWNER_SUCCESS)
       {
           //this message will only be received by the clients, since it is only SENT by the server
           //this message isn't really necessary, but we'll use it to create a sound effect in all clients when the item is used
           Player p = Main.player[Main.myPlayer];
           Main.PlaySound(6,(int)p.position.X,(int)p.position.Y,6);
           //magic mirror sound is perfect for this
       }
   }
```

In `NetSend`, we append the player ID of the person who caused the message to be sent (the one using the item), so it can be referenced in any code using this message. In `NetReceive`, we first check if the message being sent is one of ours (and not a regular server packet). If it's `USE_SPAWNER_ITEM` (received only by the server), we handle what happens server-side (running the ore spawning routine 60 times to generate 60 clumps in the world), then send a message back to the clients to indicate this happened. Sending a message back isn't strictly necessary, but it's good to know how, in case you want special effects. If the message is `SPAWNER_SUCCESS` (received only by clients), the mod plays a sound (the magic mirror sound, in this case). As before, the same number is used for the soundlistid and the soundid, due to the multiplayer glitch mentioned above.

Here's the completed class, for reference:

```csharp
public class OreHandler : GameMode
{
    const int USE_SPAWNER_ITEM = 1; //Client sends this to server
    const int SPAWNER_SUCCESS = 2;
    public int modIndex;
    public override void Initialize()
    {
        modIndex = Config.mods.IndexOf("TaienMod");
    }
    public static void AddPlatinum()
    {
        int LowX = 0;
        int HighX = Main.maxTilesX;
        int LowY = (int)Main.rockLayer;  //where the brown background and the sky background meets
        int HighY = Main.maxTilesY - 200;     //where hell and the grey background meets
        int X = Main.rand.Next(LowX, HighX); //don't touch
        int Y = Main.rand.Next(LowY, HighY); //don't touch
        int OreMinimumSpread = 2; //feel free to tweak
        int OreMaximumSpread = 6; //feel free to tweak
        int OreMinimumFrequency = 5; //feel free to tweak
        int OreMaximumFrequency = 9; //feel free to tweak
        double OreSpread = (double)WorldGen.genRand.Next(OreMinimumSpread, OreMaximumSpread + 1); //don't touch
        int OreFrequency = WorldGen.genRand.Next(OreMinimumFrequency, OreMaximumFrequency + 1); //don't touch
        WorldGen.OreRunner(X, Y, OreSpread, OreFrequency, Config.tileDefs.ID["Uranium"]);
    }
    public override void NetSend(int msg, BinaryWriter writer)
    {
        if (msg == USE_SPAWNER_ITEM)
        { 
            writer.Write((byte)Main.myPlayer);
        }
    }
    public override void NetReceive(int msg, BinaryReader reader)
    {
        if (msg == USE_SPAWNER_ITEM)
        {
            //this message will only be received by the server
            int playerID = (int)reader.ReadByte();
            for (int i = 0; i < 60; i++) AddPlatinum();
            //now we'll send one back to the clients to indicate this has happened
            NetMessage.SendModData(modIndex, SPAWNER_SUCCESS);
            NetMessage.SendData(25, -1, -1, Main.player[playerID].name + " has used a Platinum Spawner!", 255, 175f, 75f, 255f, 0);
        }
        else if (msg == SPAWNER_SUCCESS)
        {
            //this message will only be received by the clients, since it is only SENT by the server
            //this message isn't really necessary, but we'll use it to create a sound effect in all clients when the item is used
            Player p = Main.player[Main.myPlayer];
            Main.PlaySound(6,(int)p.position.X,(int)p.position.Y,6);
            //magic mirror sound is perfect for this
        }
    }   
}
```

### Step 4: Create the Modified World Class

Next, we'll set up a custom world class, located in `Global/World.cs`. This class handles initializing the subparts we've just programmed, as well as passing along messages to the mod:

```csharp
#INCLUDE "GameMode.cs"
#INCLUDE "OreHandler.cs"
public static GameMode gameMode;
public static int gameModeID;
public void Initialize() 
{
    if(Main.dedServ)
    {
        gameMode = new OreHandler();
        gameModeID=0;
        gameMode.Initialize();
    }
    else
    {
        gameMode = new GameMode();
    }
}
public void NetReceive(int msg, BinaryReader reader)
{
    gameMode.NetReceive(msg, reader);
}
public void NetSend(int msg, BinaryWriter writer)
{
    gameMode.NetSend(msg, writer);
}
```

The `#INCLUDE` lines tell the compiler to include the listed files in the compile, even though they're not normally part of the class - without these, the program will fail to compile because it can't reference the needed classes. The `Initialize()` method checks whether the code is being run by the server. If so, it uses the child class of `GameMode`, `OreHandler`, which contains all the message information and data. If not, it uses the simpler `GameMode`, which just passes along all calls as Terraria normally would, without modification. We also pass along the `NetReceive` and `NetSend` messages here.

### Step 5: Add the NetMessage Call to the Spawner Item's UseItem Method

The final step is to allow the item to send the proper NetMessage to the server, but only if the sender is a client. The following goes in `Item/Spawner.cs` (or whatever you called the spawner):

```csharp
const int USE_SPAWNER_ITEM = 1;
public void UseItem(Player p,int pid)
{
    if(Main.netMode==1) //if the sender is a client
    {
        int modIndex = Config.mods.IndexOf("TaienMod");
        //send message to start the ore routine
        NetMessage.SendModData(modIndex, USE_SPAWNER_ITEM, -1, -1, (byte)pid);
        //you don't have to declare a constant to put into the message here, you could also just use 1
    }
}
```

Note that the player ID (`pid`) is converted to a byte as it's passed to `SendModData`. Any parameters you send to this method must be converted to bytes, and you must remember the order in which they are passed. When you read this data back out (usually in `NetReceive`), you read it back in the same order, casting it back to the original types. This way you can transfer any data you need with the message, including player IDs, item IDs, NPC IDs, coordinates, and so on.

### Thank You for Reading

That's it! You should now be able to compile and have a fully-functional ore-spawning item. You can add whatever effects you like to the `UseItem` call, as well as put them in the same section where the sound effect was placed above, if you want all clients to experience them.

## See also

- [Spawning Ores](spawning-ores.md)
- [How to Create a Custom World Generator](custom-world-generator.md)
- [How to Make an Item Use Scripting](item-use-scripting.md)
