# Common Mod Pitfalls

These are mistakes that show up again and again in real tConfig mods, each taken from code that shipped in a mod in the ModPacks folder. They compile fine, so the ModPack Builder won't warn you about any of them. Most only show up at runtime, sometimes only in multiplayer or after a reload.

> **How these were found.** Each pattern was found by reading the source of the named mod. None of them were reproduced in game. The "why it's wrong" text describes what the code does, and where the intent was unclear it says so. If a pattern bites you, check it in game before you assume the wiki is right.

## Random number traps

### `Next(0)` and `Next(1)`

`Random.Next(n)` returns a value from `0` up to but not including `n`. So `Next(1)` always returns `0`, and `Next(0)` also returns `0`.

```csharp
if (Main.rand.Next(1) == 1)   // never true: the chance is zero
    npc.AddBuff("Frozen", 9000, false);

if (Main.rand.Next(0) == 0)   // always true: the chance is 100%
    Item.NewItem(...);
```

Seen in: Mystic Horizons (All Beam, All Beam 2, Ice Beam: the Frozen buff never applies); Thorium (Toxic Hilt: always drops).

**Fix:** use `Next(2)` for a 50% chance, `Next(100) < 25` for 25%, and so on. A chance of 1 in 1 is a guaranteed effect, so write it without the random call.

### Integer division inside random or float expressions

`/` between two integers is integer division. `Main.rand.Next(10) / 100` is always `0`, because the random value is always smaller than 100.

```csharp
rotation += -0.6f + (Main.rand.Next(10) / 100);   // the random part is always 0
```

Seen in: Mystic Horizons, Ridley's four shots (the random spread was removed).

The same thing happens with colour values: `(float)(brightColor.R / 127)` gives `0`, `1` or `2`, not a fraction. Seen in: Mystic Horizons, Metroid morph ball.

**Fix:** make one side a float: `Main.rand.Next(10) / 100f`, or `brightColor.R / 127f`.

## Statements that look like they're inside an `if`

Without braces, an `if` controls only the next statement. Anything after it on the same line runs every time.

```csharp
if (CHARGE == 100 && CD >= 3)
    Pindex = Projectile.NewProjectile(...);
CD = 0;
P.Kill();   // runs on every tick, so the projectile dies on its first AI tick
```

Seen in: Poro's MWNN (Charging Pineapple).

**Fix:** always use braces around the body of an `if` that has more than one statement.

## Copy-paste variable mistakes

Mods are often copied from each other, and the copy keeps the wrong name.

```csharp
Dust dustDust3 = Main.dust[dust2];   // should be dust3
```

Seen in: Poro's MWNN (Electro Beam). Other examples in the same code: `if (randomNum == 2)` where `randomNum3` was meant (Poro's `AddAlphaChest`), and `sX *= sqrt;` twice where the second line should scale `sY` (Poro's Robot Eye).

**Fix:** after pasting a block, read every variable name in it against the block it came from.

## Two toggles that undo each other in one tick

```csharp
if (F && player.detectCreature && player.findTreasure && player.nightVision) { /* set all three false */ }
if (F && !player.detectCreature && !player.findTreasure && !player.nightVision) { /* set all three true */ }
```

The first `if` turns everything off, and the second one, evaluated in the same tick, turns it back on. Seen in: Mystic Horizons (X-Ray Scope), which can then never be turned off with F.

**Fix:** put the change in an `else if`, or read the key once into a bool and branch on that.

## Static state is shared by every player and every item

A `static` field exists once for the whole game, not once per player or per item.

```csharp
static int chargelevel = 0;   // shared by every player using the weapon
static bool LightOn = false;  // one wire toggles every block of this type
```

Seen in: Mystic Horizons (Charge Beam, Light Stone and Light Dirt Blocks, the morph ball `ballrot`).

**Fix:** keep per-player state on the `ModPlayer` (`Global/Player.cs`) or per-NPC/projectile state in `ai[]`, `localAI[]` or instance fields, and reset it when the thing is removed.

## Drawing code that does game logic

`PreDraw`, `PostDraw` and any `DrawChain`-style helper run only where the game draws, which means:

- they run at frame rate, so timers and damage depend on FPS;
- they never run on a dedicated server, so damage applied there never happens;
- they can run more than once per frame or not at all (for example, when the item is off screen).

```csharp
public void PostDraw(SpriteBatch SB)
{
    DrawChain(projectile.position, End, "VLAZ0R", SB);  // this also deals damage inside
}
```

Seen in: Poro's MWNN (Laser), Mystic Horizons (Shit Laser, Rainbow Cannon Laser, USP reload and hotkey timers in `PostDraw`).

**Fix:** keep damage, timers and input in `AI`, `Kill`, `UseItem` or `HoldStyle`. Keep `PreDraw` and `PostDraw` for drawing.

Related: a laser's `DrawChain` that does `return;` inside its link loop (on the first solid tile) also stops drawing and damage for every later link. Seen in Poro's MWNN and Mystic Horizons.

## Spawn checks that mix units

Player positions are in pixels. Tile constants such as `Main.worldSurface` and `Main.rockLayer` are in tiles. Comparing them directly makes the condition mean something other than what the code says.

```csharp
if (Main.player[playerID].position.Y < Main.rockLayer)   // pixels compared with tiles
```

Seen in: Thorium (Ent, Kobald, Black Bat, the Gold mobs). The intended threshold is unclear in each case, so check the real spawn rate in game before changing it.

**Fix:** divide the position by 16 (`position.Y / 16f`) before comparing with a tile value.

## Casting tile IDs and stack sizes to `byte`

Tile types are `ushort` in tConfig, and item stacks can be larger than 255. Casting either to `byte` silently drops the high bits.

```csharp
Main.tile[x, y].type = (byte)Config.tileDefs.ID["Mailbox"];  // IDs above 255 wrap around
W.Write((byte)In.stack);                                     // stacks above 255 wrap around on save
```

Seen in: Poro's MWNN (tile replacement, `ItemSave`, `Send`, `KillTile`), Mystic Horizons (`sub()` helpers in Dark World Portal).

**Fix:** use `(ushort)` for tile types, and write stacks with `W.Write(In.stack)` (an `int`) so the value isn't truncated.

## Fields and static initialisers that run too early

Static field initialisers run when the type loads, which is before the world, the player or `Config` exists.

```csharp
public static Player MYP = Main.player[Main.myPlayer];           // Mystic Horizons
static int tileWidth = Main.tile.GetUpperBound(0) - 1;            // Mystic Horizons (WIP)
static Notice Null = new Notice();                                 // its constructor reads a static array that may not be set yet
```

**Fix:** set these in the `Initialize` hook (or the first `UpdatePlayer`/`UpdateWorld` call), and check for `null` before using them.

## Initialise indices to `-1` and check them

Using a `-1` index without a check throws `IndexOutOfRangeException`.

```csharp
int ls = -1;
if (!FindLS())
    ls = NPC.NewNPC(...);   // only set when no light-stream NPC already exists
NPC Ls = Main.npc[ls];      // throws when FindLS() was already true, because ls is still -1
```

Seen in: Mystic Horizons (Boss light stream).

Also, `NPC.NewNPC` and `Projectile.NewProjectile` return an index that can be invalid when there is no free slot. Mods index `Main.npc[NewNPC(...)]` straight away without checking (Thorium's six buffs, Mystic Horizons' Phantoon parts). Check the value before using it.

**Fix:** set indices to `-1` and test `>= 0` before use. Check the return value of spawn calls.

## `Kill()` runs on every client

`Kill()` is called on each machine that is simulating the projectile, not only the owner's. Anything in `Kill` that changes the local player or the world happens once per client.

```csharp
public void Kill()
{
    int x = (int)projectile.position.X;
    Main.player[Main.myPlayer].position.X = x - 15;   // every client moves ITS OWN player
}
```

Seen in: Mystic Horizons (Red Elemental Bullet). Also Ultra Beam (extra projectiles on each client), and Jumpy Rocket's `PostKill`, which launches every active player instead of only the ones near the rocket.

**Fix:** gate owner-only effects with `if (projectile.owner == Main.myPlayer)`, and limit player effects by distance or team.

## Networking that does nothing

If a mod's `NetReceive` branches are all commented out, the mod sends messages that nothing handles. Seen in: Mystic Horizons (the TFS messages), and in Plane, whose server branch is commented out.

Also check the index used for `NetMessage.SendModData`. `Config.mods.IndexOf("Name")` only finds top-level mods. Nested mods (for example Plane and Evil Bunny, which sit under Mystic Horizons) may return `-1`, which breaks sending. This was not tested in game, so confirm the value in the ModPack Builder before relying on it.

## Dead code that looks like it does something

- `Kill()` that spawns a projectile of type `30` and then immediately kills it. Seen in: Thorium (Duress), Poro's MWNN (Cursed Drone, Alpha, King Eyeball), Mystic Horizons (Plane). This does nothing.
- `if (false) { ... }` blocks, and `bool UseTheOtherWay = true;` followed by `else projectile.AI(true);`. The `else` branch never runs. Seen in: Mystic Horizons (Metroid ball, Screw Attack, Speed Booster).
- A `catch { }` that swallows everything. Seen in: Mystic Horizons (`Initialize`, the Phazon ore count), Thorium, Poro's MWNN (`Load`). A silent catch hides the first error and leaves the mod half set up.

## Debug output left in the shipped code

A `static readonly bool Debug = true;` is easy to forget. Seen in: Mystic Horizons (Plane). With it on, `Main.NewText` runs in `AI` every tick, so chat fills up.

Other debug leftovers seen: a debug HUD drawn in `PostDraw` (USP), a `"here!"` string drawn on every frame (Plane), `Main.NewText` inside `DamageNPC` (Leaf Tornado, which also prints on every hit), and a `Main.NewText` inside a `TotalRotate` that runs each tick (Shit Laser).

**Fix:** gate debug output behind a single `const bool`, and set it to `false` before you ship.

## File and world operations that destroy data

- `new FileStream(path, FileMode.Create)` **truncates** the file to zero bytes, even if you only meant to read it. Seen in: Mystic Horizons (`TScript`), where the path also contains a typo (`Terraira`). Use `FileMode.Open` for reading.
- `WorldGen.clearWorld()` and `WorldGen.generateWorld(...)` replace the current world. `SaveAndQuit` in an `Initialize` hook closes the game on load. Seen in: Mystic Horizons (Dark World Portal, which is WIP but is in the shipped folder).

**Fix:** only do these when the player explicitly asks for them, and never from an `Initialize` or `Update` hook.

## Setting AI state that never gets reset

A timer or flag that is set but never cleared causes the effect to stop for good. Seen in:

- Mystic Horizons (Metroid Frozen): `DontRun` is set to `true` when a duplicate buff is found and never set back, so the freeze stops working for every NPC.
- Mystic Horizons (Serris Head): `npc.dontTakeDamage = true` is set in one branch, and nothing in the file sets it back to `false`.

Also check `npc.netUpdate = true;` set on every tick. Several mods do this, which forces a network sync each frame and costs bandwidth in multiplayer. Set it only when something changed.

## Cooldowns that never hold

```csharp
npc.ai[3] = 101f;   // set a cooldown...
...
npc.ai[3] = 0;      // ...then overwritten a few lines later, so the cooldown never holds
```

Seen in: Thorium (Dragon Hornet, Queen Bee). When you set an `ai[]` slot for a cooldown, check that nothing later in the same method writes the same slot.

## A checklist before you ship

- Did you compare with `Next(n)` where `n` is 0 or 1? (see *`Next(0)` and `Next(1)`*)
- Are there any `/` between two `int`s that should be float? (see *Integer division*)
- Does every `if` with more than one statement use braces? (see *Statements that look like they're inside an `if`*)
- Did you check every variable name in a block you copied? (see *Copy-paste variable mistakes*)
- Does any static field hold per-player or per-item state? (see *Static state is shared*)
- Is damage or a timer inside a draw method? (see *Drawing code that does game logic*)
- Are you casting tile IDs or stack sizes to `byte`? (see *Casting tile IDs*)
- Is there a `Kill()` that changes the local player or the world? (see *`Kill()` runs on every client*)
- Is `Debug` or any `Main.NewText` in an AI hook left on? (see *Debug output*)
- Is a file opened with `FileMode.Create` for reading? (see *File and world operations*)

## Parameters passed by value can't change the caller's value

```csharp
public void DealtPVP(double damage, Player enemyPlayer)
{
    damage = enemyPlayer.statDefense + projectile.damage;   // changes a local copy only
}
```

Seen in: Obsidian Admiral (`DamagePVP(Player, int damage, Player)`), Battering Ram, Jousting Lance, Heat Lance, Red Mist Round, Anti Material Round. The assignment does nothing. If the hook is supposed to change the damage, the parameter must be `ref`, and the hook's signature must match the one tConfig calls (see *tconfig-classes.md*). Check which form is in use before you rely on the value.

## Assignments to a copy of a struct

```csharp
ModGeneric.Pair<Vector2, int> pair = lockedBy[i];   // Pair is a struct: this is a copy
pair.B = player.whoAmi;                             // the list entry is not changed
```

Seen in: Awesome Christmas (`Lock`, `Save`). Reading a struct out of a `List` or array gives you a copy. Assign back to the list (`lockedBy[i] = pair;`) or use a class if you need to change it in place.

## More checklist items

- Do any `DealtPVP`, `DamageNPC` or other hooks assign to a parameter without `ref`? (see *Parameters passed by value*)
- Do you change a struct you read from a list or array? (see *Assignments to a copy of a struct*)
