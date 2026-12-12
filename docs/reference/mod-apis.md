# Mod APIs: Functions Other Mods Can Call

Some mods expose functions for other mods to call. This page lists the two
sets in the collection checked for this wiki: **Accessory Slots+** and
**Achievements**. Both are reached through `Codable.RunGlobalMethod` (see
[Using Codable.RunMethod, RunGlobalMethod & More](../guides/codable-runmethod.md)).
The signatures are copied from each mod's source; the comments are the mod
authors' own.

## Accessory Slots+

Defined in `Global\World.cs` as `ModWorld` members. They read and change the
accessory slots of the local player, or of a player by index.

| Function | Returns | Notes |
|---|---|---|
| `ExternalGetNumAccessorySlots()` | `int` | The number of extra slots (the `slots` setting). |
| `ExternalGetAccessorySlots()` | `Item[]` | The local player's slots. |
| `ExternalGetAccessorySlotsFor(int player)` | `Item[]` | Slots for a player index. A negative index means the local player. |
| `ExternalSetAccessorySlot(int slot, Item item)` | - | Sets a slot on the local player. |
| `ExternalSetAccessorySlotFor(int player, int slot, Item item)` | - | Sets a slot on a player index. A negative index means the local player. |

### Getting the delegates

Accessory Slots+ calls `Codable.RunGlobalMethod("ModWorld", "ExternalInitAccessoriesDelegates", ...)`
and passes these five delegates, in this order:

1. `Func<int>` - `ExternalGetNumAccessorySlots`
2. `Func<Item[]>` - `ExternalGetAccessorySlots`
3. `Func<int, Item[]>` - `ExternalGetAccessorySlotsFor`
4. `Action<int, Item>` - `ExternalSetAccessorySlot`
5. `Action<int, int, Item>` - `ExternalSetAccessorySlotFor`

None of the three mods in this collection defines `ExternalInitAccessoriesDelegates`
itself, so the parameter list above is taken from the call. A mod that wants
these would define a `ModWorld.ExternalInitAccessoriesDelegates` method taking
the same five delegates in the same order.

### Slot numbers for accessory hooks

When Accessory Slots+ calls an item's `CanEquip`, `AccCheck`, `OnEquip`, or
`OnUnequip`, it passes the slot as **negative** (`-slot - 1`). So mods that add
their own slots can tell them apart from vanilla armor slots 3-7. See
[Classes & Hooks: Item](../reference/classes/tconfig-classes.md#item).

## Achievements

Defined in `Global\Player.cs` as `ModPlayer` static members. Other mods register
achievements and report progress through these.

### Functions

| Function | Returns | Scope |
|---|---|---|
| `ExternalAddAchievement(string apiName, string category, string title, string description, string parent = null, int value = 10, Texture2D tex = null, bool hidden = false)` | - | Registers an achievement. `parent` is the `apiName` of the achievement it sits under. |
| `ExternalConfigAchievementNetMode(string[] apiNames, int netMode)` | - | `1` multiplayer, `0` singleplayer, `-1` either. |
| `ExternalConfigAchievementDifficulty(string[] apiNames, int difficulty)` | - | Flags: `1` soft, `2` medium, `4` hard. Add them together; `7` (the default) means all. |
| `ExternalConfigAchievementHardmode(string[] apiNames, int hardMode)` | - | `1` pre-Hardmode, `2` Hardmode, `3` either. |
| `ExternalConfigAchievementProgress(string apiName, object progressMax, Func<object,object,string> progressParser = null)` | - | Adds a progress bar. `progressParser` formats the text; the default prints `value / max`. |
| `ExternalGetAchieved(string apiName)` | `bool` | Whether the achievement is unlocked. |
| `ExternalAchieve(string apiName, Texture2D tex = null)` | `bool` | Unlocks an achievement. *Local only: singleplayer, or the client in multiplayer.* |
| `ExternalAchievePlayer(int playerId, string apiName)` | - | Unlocks for one player. *Server only.* |
| `ExternalAchieveAllPlayers(string apiName)` | - | Unlocks for everyone. *Server only.* |
| `ExternalGetAchievementProgress(string apiName)` | `object[]` | `{ progress, progressMax }`, or `null` if the achievement doesn't exist. |
| `ExternalSetAchievementProgress(string apiName, object value, Texture2D tex = null)` | `bool` | Sets progress. Unlocks the achievement when progress reaches the maximum. |
| `ExternalAchievementProgress(string apiName, object value, Texture2D tex = null)` | `bool` | Adds `value` to the current progress (`int` or `double`). Passing `null` sets progress to `null`. *Local only.* |
| `ExternalAchievementProgressPlayer(int playerId, string apiName, object value)` | - | Adds progress for one player. *Server only.* |
| `ExternalAchievementProgressAllPlayers(string apiName, object value)` | - | Adds progress for everyone. *Server only.* |
| `ExternalGetAchievementInfo(string apiName)` | `object[]` | `{ apiName, category, title, description, value, tex, hidden, netMode, difficulty }`, or `null`. |

Example, from Accessory Slots+:

```csharp
AddAchievement("SHK_AS+_OVERKILL", "", "Overkill!",
    "Have an accessory equipped in each accessory slot.",
    "TERRARIA_GETACC", 20, Main.itemTexture[Config.itemDefs.byName["Anklet of the Wind"].type], false);
```

The fifth argument, `"TERRARIA_GETACC"`, is the parent. The achievement appears
under it.

### Getting the delegates

Achievements calls `Codable.RunGlobalMethod("ModWorld", "ExternalInitAchievements")`
and then `Codable.RunGlobalMethod("ModWorld", "ExternalInitAchievementsDelegates", ...)`.
On a dedicated server it uses `ModWorld`; otherwise it uses `ModPlayer`. A mod that wants to
register achievements defines `ExternalInitAchievementsDelegates` with these
15 parameters, in this order:

1. `Action<string,string,string,string,string,int,Texture2D,bool>` - `AddAchievement`
2. `Action<string[],int>` - `ConfigNetMode`
3. `Action<string[],int>` - `ConfigDifficulty`
4. `Action<string[],int>` - `ConfigHardmode`
5. `Action<string,object,Func<object,object,string>>` - `ConfigProgress`
6. `Func<string,bool>` - `GetAchieved`
7. `Func<string,Texture2D,bool>` - `Achieve`
8. `Action<int,string>` - `AchievePlayer`
9. `Action<string>` - `AchieveAllPlayers`
10. `Func<string,object[]>` - `GetProgress`
11. `Func<string,object,Texture2D,bool>` - `SetProgress`
12. `Func<string,object,Texture2D,bool>` - `Progress`
13. `Action<int,string,object>` - `ProgressPlayer`
14. `Action<string,object>` - `ProgressAllPlayers`
15. `Func<string,object[]>` - `GetAchievementInfo`

Accessory Slots+ keeps `Achieve` for later use and calls `AddAchievement` during
this method. See the Accessory Slots+ source for a working example. Awesome Christmas also defines this method in `Global\Player.cs`, so it receives the same delegates.

## See also

- [How a tConfig Mod Is Put Together](../guides/mod-anatomy.md) - how these functions fit into a mod's structure.
- [Using Codable.RunMethod, RunGlobalMethod & More](../guides/codable-runmethod.md) - the calling mechanism.
- [Classes & Hooks reference](classes/tconfig-classes.md) - the hooks each class can define.
