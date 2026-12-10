# Making a Custom Invasion

## Setting Up the Invasion

In `Yourmodnamefolder\Global\World.cs`, you have to add a static boolean - let's name it `customInvasionActive`.

If you also want a counter for how many NPCs you've killed for that invasion, and warnings, add some static ints: `customInvasionCount` and `customInvasionWarn`, plus a boolean to say it needs to give a warning: `needsToWarn`.

Updating these values needs to be configured in `UpdateWorld`.

You'll also want some warning/start/stop text, so let's add that too, via methods. Let's take a look at our code:

```csharp
public static bool customInvasionActive = false; // le invasion boolean
public static bool needsToWarn = false; // le warning boolean
public static int customInvasionCount = 0; // le counter
public static int customInvasionWarn = 1800; // le warning message timer
public static int invasionDir = 1; // it is coming from the west or from the east?
// ----------------------------------------------------------------------------
public static void Initialize() { // reset everything
    customInvasionActive = false;
    needsToWarn = false;
    customInvasionCount = 0;
    customInvasionWarn = 1800; // 1800 frames is 1/2 minute.
    invasionDir = 1;
}
// ----------------------------------------------------------------------------
public static void StartCustomInvasion() {
    customInvasionActive = true; // let te invasion be active (logic)
    customInvasionCount = 0; // reset it to avoid cheating
    customInvasionWarn = 1800;
    needsToWarn = false;
    if (Main.netMode == 0) Main.NewText("The custom invasion has arrived!);
    else NetMessage.SendData(25, -1, -1, "The custom invasion has arrived!", 255, 255f, 255f, 255f, 0);
}
// ----------------------------------------------------------------------------
public static void EndCustomInvasion() {
    customInvasionActive = false; // let te invasion be inactive (logic)
    customInvasionCount = 0; // reset it to avoid cheating
    customInvasionWarn = 1800;
    needsToWarn = false;
   if (Main.netMode == 0) Main.NewText("The custom invasion has been defeated!");
    else NetMessage.SendData(25, -1, -1, "The custom invasion has been defeated!", 255, 255f, 255f, 255f, 0);
}
// ----------------------------------------------------------------------------
public static void SendWarning() {
    if (invasionDir == 1) {
        if (Main.netMode == 0) Main.NewText("The custom invasion is coming from the west!");
    else NetMessage.SendData(25, -1, -1, "The custom invasion is coming from the west!", 255, 255f, 255f, 255f, 0);
    }
    else if (invasionDir == -1) {
    if (Main.netMode == 0) Main.NewText("The custom invasion is coming from the west!");
    else NetMessage.SendData(25, -1, -1, "The custom invasion is coming from the west!", 255, 255f, 255f, 255f, 0);
    }
}
```

## Updating the Invasion

Now we need to let it be updated: when to start/stop/send messages. That's where `UpdateWorld` comes in.

```csharp
public static void UpdateWorld() {
    if (needsToWarn) { // if it's warning time
        customInvasionWarn--; // lower it by 1 per frame
    }
    if (customInvasionWarn == 1799) { // 1 less then max
        // set direction
        if (Main.rand.Next(2) == 0) invasionDir = -1;
        else invasionDir = 1;
        SendWarning(); // and send the message
    }
    if (customInvasionWarn <= 0) { // if the warning counter is less or equal to 0
        needsToWarn = false; // not warning time anymore
    }
    if (customInvasionCount >= 150) { // if over or equal to 150 invasion npcs killed
        EndCustomInvasion(); // end the custom invasion
    }

    if (Main.rand.Next(100000)) { // optional: let the invasion be started at random
        needsToWarn = true;
    }
}
```

Now we have to say when an invasion NPC is killed. Set this in the `.cs` file of that NPC:

```csharp
public void NPCLoot() { // code when an npc dies
    if (ModWorld.customInvasionActive) // when the invasion is active
        ModWorld.customInvasionCount++; // let the counter go up by 1
}
```

## Save/Load the Invasion State

What if you exit the world and rejoin? That's why the Save/Load methods exist. These methods are called after `Initialize`, so don't worry.

```csharp
public void Save(BinaryWriter W) {
    // write everything
    W.Write(customInvasionActive);
    W.Write(customInvasionCount);
    W.Write(customInvasionWarn);
    W.Write(invasionDir);
    W.Write(needsToWarn);
}
public void Load(BinaryReader R, int V) {
    // now load everything from the save data
    customInvasionActive = R.ReadBoolean();
    customInvasionCount = R.ReadInt32();
    customInvasionWarn = R.ReadInt32();
    invasionDir = R.ReadInt32();
    needsToWarn = R.ReadBoolean();
}
```

## Letting the Invasion Start/Stop

You can start the invasion however you want, like with a summoning item:

```csharp
public void UseItem(Player P, int PID) {
    ModWorld.needsToWarn = true; // set it to true. invasion will start.
    Main.PlaySound(15, -1, -1, 0); // play the summoning sound (optional)
}
```

Or you can do it when an NPC dies (`void NPCLoot()`), when one spawns (`bool SpawnNPC(int, int, int)`), when a player dies (`void PostKill(Player, double, int, bool, string)`), or other hooks.

Stopping the invasion is already handled in `World.cs` / `UpdateWorld()`, covered above in "Updating the Invasion".

## How to Let the Invasion's NPCs Spawn

It's very easy - you have to put this in the NPC's `.cs` file:

```csharp
public bool SpawnNPC(int x, int y, int PID) {
    if (ModWorld.customInvasionActive && Main.rand.Next(3) == 0) { // when the invasion is active, and a 1 in 3 chance
         return true; // let the npc be spawned
    }
    return false; // else: nope.avi
}
```

## Making the NPC's maxSpawns During the Invasion Ultra High

This is why `ModGeneric.UpdateSpawn()` is great. (This goes in the file `Yourmodsname\Global\Generic.cs`.)

```csharp
public void UpdateSpawn() {
    if (ModWorld.customInvasionActive)
        NPC.maxSpawns = 30; // allows a total of 30 npc being active

    // optional: let the invasion's npcs be the only one who spawn
    for (int n = 0; n < Main.npc.Length; n++) {
        NPC N = Main.npc[n];
        if (N.townNPC) continue; // ignore town npcs
        if (N.type == Config.npcDefs.byName["thenpcsname"].type || N.type == Config.npcDefs.byName["theothernpcsname"].type) continue // ignor the npc's of the invasion
        Main.npc[n].active = false; // all other npcs: be unactive (lets them disappear)
    }
}
```

## See also

- [Enemy NPC Tutorial](enemy-npc.md)
- [How to Create a Custom AI for NPCs](custom-npc-ai.md)
- [Making Custom Biomes](custom-biomes.md)
- [NPC Attributes](../reference/attributes/npc-attributes.md)
