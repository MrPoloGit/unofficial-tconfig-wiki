# How a tConfig Mod Is Put Together

The tutorials show you how to make one item or one NPC. This page explains the
whole mod: how the folders are laid out, which file becomes which class, and the
conventions real mods use to share data and talk to each other. Everything here
was checked against three working mods: **Accessory Slots+**, **Achievements**,
and **Advanced Crafting Menu 2**, plus the **Avalon v1** folder for the list of
content folders.

## The Mod Folder

Every mod is one folder inside your ModPacks folder:

```text
C:\Users\<you>\Documents\My Games\Terraria\ModPacks\<Mod Name>\
```

Typical contents:

| Path | What it's for | Seen in |
|---|---|---|
| `Settings.json` | Options the player sees in the tConfig settings menu. See [Settings.json](#settingsjson). | Accessory Slots+, Advanced Crafting Menu 2 |
| `Global\` | Mod-wide code. The files here map to special classes, see [Global files](#global-files-and-the-classes-they-become). | All three |
| `Item\` | One `.ini` + `.png` (+ optional `.cs`) per custom item. `Item\Item.cs` holds code that applies to **every** item in the mod. | All three |
| `NPC\` | Same idea for NPCs. `NPC\NPC.cs` holds code that applies to every NPC. | Achievements |
| `Gore\` | PNG textures, looked up by file name. See [Gore textures](#gore-textures-are-looked-up-by-name). | All three |
| `Buff\`, `Projectile\`, `Tile\`, `Wall\`, `Prefix\`, `Sound\` | Content folders for the other types, following the same pattern as `Item\`. | Avalon v1 |

The compiled output (a `.dll` in the sample folders) ends up in the mod folder
too. The [Basic Item tutorial](../tutorials/basic-item.md) describes `.exe` and
`.obj` output instead, so check what your build produces.

## Naming Rules

- **The file name is the content name.** `Item\Electrum.ini`, `Item\Electrum.png`,
  and `Item\Electrum.cs` all belong to one item called Electrum. See
  [How to Make a Basic Item](../tutorials/basic-item.md).
- **Code files contain bare members, not whole classes.** A file like
  `Accessory Slots+\Item\Item.cs` is just one method, with no `class`, no `using`
  lines, and no namespace. tConfig wraps the file for you. Some mods are the exception. Seven mods in the collection declare C# namespaces in their `.cs` files: BaseMod, Xbox Controller Mod, Portal Gun, Magic Mirror Hotkey, Mystic Horizons, Gamepad Mod, and Xbox Controller. BaseMod is a compiled library written as ordinary C# (`namespace BaseMod`, `using` lines, full classes) that builds to `BaseMod.dll`. Files can still declare
  their own classes when they need to, such as `GuiAccessorySlots : Interfaceable`
  in Accessory Slots+ or `Notifier` in Achievements.
- **Namespace mods that declare the tConfig classes themselves.** Every namespace mod in the
  collection also writes its `public class ModWorld` and `ModPlayer` explicitly, and all but Gamepad
  Mod also write `ModGeneric`, instead of leaving the wrapping to tConfig (Xbox Controller Mod has 13 files in `namespace XInputMod`).
  Most other mods leave that wrapping to tConfig. Whether tConfig still finds these classes when
  they're declared this way is untested.
- **Some mod folders hold other mods inside them.** In the collection checked, 14 folders contain a full mod layout (`Item\`, `Global\`, and so on) one level down. Examples are `Mystic Horizons\Metroid Mod` and `GodMode 3\GodMode 1`. This wiki doesn't confirm how the ModPack Builder treats nested folders, so check the builder's output before relying on one.
- **`#INCLUDE` pulls in another file from the same folder.** Achievements'
  `Global\World.cs` starts with `#INCLUDE "Notifier.cs"`. For other folders and
  the full syntax, including the relative `../` form that Caster uses (`#INCLUDE "../Spell/Lib/Include.cs"`), see [Using Codable.RunMethod, RunGlobalMethod & More](codable-runmethod.md#include).
- **Files in `Item\`, `NPC\` and the others apply to one item or NPC.** Only
  `Item\Item.cs` and `NPC\NPC.cs` (the "global" files) apply to every item or
  every NPC in the mod. Accessory Slots+ defines `AccCheck` in `Item\Item.cs`, so
  the rule applies to every item in that mod, not one.

### Key spelling

Some mods misspell or miscase `.ini` keys that the wiki lists correctly. Examples in the collection:
`Ammount` (The Kase mod 3.9, Industrail Revloution mod 1.5) for `Amount`, `widith` (Poro's
Dutvutanian Mod) for `Width`, `placeStlye` (Kase, Industrail Revloution) for `placeStyle`,
`killpretendType` (GodMode 3, Glue & Paint Gun, Mech Stander) for `killPretendType`,
`animationtype` (Kase, Jensen's Moon Mod) for `animationType`, and `NoSunlight` (RenzPack) or
`noSunLight` (Flashkirby's Weapons, Jensen's Moon Mod) for each other. The folder doesn't show whether
tConfig matches keys case-sensitively, or whether a misspelled key is ignored or breaks the item.
If a value in one of these mods seems to do nothing, check the spelling first.

## Global Files and the Classes They Become

Files in `Global\` are compiled into the mod's global classes. These are the
ones the three mods use:

| File | Class | Hooks and members used by the mods |
|---|---|---|
| `Global\Player.cs` | `ModPlayer` | `Initialize()`, `CreatePlayer(Player)`, `Save(BinaryWriter)`, `Load(BinaryReader, int)`, `UpdatePlayer(Player)`, `PostKill(...)`, `DealtPlayer(...)`, `DealtPVP(Player, ref int, Player)` |
| `Global\World.cs` | `ModWorld` | `Initialize()` or `Initialize(int modId)`, `NetReceive(int, BinaryReader)`, `PlayerConnected(int)`, `PostDraw(SpriteBatch)`, `PreDrawPlayerEquipment(SpriteBatch)`, `RegisterOnScreenInterfaces()`, `UpdateWorld()`, `KillTile(int, int, Player)`, `PreDrawAvailableRecipes(SpriteBatch)` |
| `Global\Generic.cs` | `ModGeneric` | `OnRecipeRefresh()` |
| `Global\<anything>.cs` | Helper code | Any helper class or struct, e.g. `Pair<T,R>` in `Pair.cs` or `Achievement` in `Achievement.cs` |
| `Item\Item.cs` | Every item in the mod | `PostItemCheck(Player, int)` (Achievements), `AccCheck(Player, int)` (Accessory Slots+) |
| `NPC\NPC.cs` | Every NPC in the mod | `DealtNPC(double, Player)` (Achievements); `PreAI()` and `PostAI()` (True Invisibility, which sets the local player's `dead` flag around each NPC AI step) |

The full list of hooks for each class, with signatures, is in the
[Classes & Hooks reference](../reference/classes/tconfig-classes.md).

### Members are shared across the mod

Because `ModPlayer` and `ModWorld` are ordinary classes, anything in them can be
used from any file in the same mod:

- `ModPlayer.accessories` is declared in `Global\Player.cs` and read in
  `Item\Item.cs` (Accessory Slots+).
- `ModWorld.MSG_ITEM`, `ModWorld.MODE_CLIENT`, and similar constants are declared in
  `Global\World.cs` and used in other files (Achievements and Accessory Slots+).
- `ModWorld.notifiers` (Achievements) is used by `ModPlayer` and by the
  on-screen interface class.

### Initialize and Save/Load

- `ModWorld.Initialize` can take `int modId`, the mod's index, which you need for
  `NetMessage.SendModData`. Accessory Slots+ stores it and then sets up its
  arrays. Achievements stores it and returns early on a non-dedicated-server
  run.
- Some mods build their textures in a `static ModWorld()` constructor instead of `Initialize` (HP Bars and Shockah HP Bars do this). The constructor runs once when the class is first used, not each time a world loads. It returns early when `Main.dedServ` is true, so the server skips the texture work.
- The name passed to `Config.mods.IndexOf` must match the mod's name exactly. Caster and YYY Ride 1337 use their folder names. YYY Ridable NPCs uses `"YYYRidable"`, but its folder is `YYY Ridable NPCs`, so the lookup probably returns -1 and its network messages may fail. Dual wielding uses `"Dual Wielding"` against a folder named `Dual wielding`, which is a capitalisation mismatch; whether the lookup is case-sensitive wasn't checked. Revisory (a copy of the Dual Wielding code, in folder `Revisory`) also looks up `"Dual Wielding"`, so its network index belongs to a different mod or is -1. Other names that have no top-level folder: `"Evil Bunny"` and `"Plane"` (both in Mystic Horizons, nested one level down) and `"Wandering Earth"` (Poro's MWNN Mod's Junkyard, no folder at all). Nested mods don't appear to be top-level entries, so these probably return -1. This was read from the source and wasn't tested in game.
- Caster's `ModWorld.Initialize()` takes no parameters. It finds its own index with `Config.mods.IndexOf("Caster")`, which is an alternative to the `modId` argument.
- `ModPlayer.Initialize()` takes **no parameters** in Accessory Slots+ and Achievements. Experience is the exception: its `Global\Player.cs` has `public static void Initialize(int ModIndex)`, which is untested for whether tConfig passes the index.
  Achievements calls it from `CreatePlayer`. Accessory Slots+ calls it from `Load`
  before reading anything.
- Both mods put their per-player data in `Save` and `Load`. `Load` starts with
  `Initialize()`, and its reads are wrapped in `try { ... } catch (Exception) {}`
  so an old save with a different layout doesn't crash the game. Accessory Slots+
  writes exactly `Settings.GetInt("slots")` item slots, so `Save` and `Load` have
  to agree on the count.

## Settings.json

`Settings.json` declares options that appear in the tConfig settings menu. Read
them from code with `Settings.GetInt("name")`, `Settings.GetBool("name")`, `Settings.GetString("name")` (for `string` settings, 16 calls), or `Settings.GetChoice("name")`. `GetChoice` returns the chosen `value` string. Two more types appear in the folder: `keybind` (Magic Mirror Hotkey stores a key name such as `"Up"`, with `serverSynced: false`) and `string` (Life Bars' `testString`, default `"A"`). The `keybind` and `string` getters weren't traced here.

Integer setting, from Accessory Slots+:

```json
{
	"settings": {
		"slots": {
			"display": "Extra accessory slots",
			"type": "int",
			"serverSynced": true,
			"ingameLock": true,
			"rangeMin": 1,
			"rangeMax": 15,
			"default": 3
		}
	}
}
```

Boolean setting, from Advanced Crafting Menu 2:

```json
{
	"settings": {
		"toggle": {
			"display": "Togglable",
			"type": "bool",
			"displayTrue": "Yes",
			"displayFalse": "No",
			"default": false
		}
	}
}
```

Choice setting (a dropdown), from Boss HP Bar. `choices` lists the options, each with a stored `value` and a `display` label:

```json
{
	"settings": {
		"style": {
			"display": "Theme",
			"type": "choice",
			"choices": [
				{ "value": "off", "display": "Disabled" },
				{ "value": "horizontal_bottom", "display": "Horizontal, bottom" },
				{ "value": "circular_bottomleft", "display": "Circular, bottom-left" }
			],
			"default": "horizontal_bottom"
		}
	}
}
```

| Key | Used with | Meaning |
|---|---|---|
| `display` | all | Label shown in the settings menu |
| `type` | all | `int`, `bool`, `choice`, `keybind`, or `string` |
| `default` | all | Value used before the player changes it |
| `rangeMin`, `rangeMax` | `int` | Allowed range |
| `displayTrue`, `displayFalse` | `bool` | Text shown for each state |
| `serverSynced` | `int` | Used by Accessory Slots+ on a multiplayer server. The meaning is inferred from the name; the sources checked here don't document it. |
| `ingameLock` | `int` | Used by Accessory Slots+. The meaning is inferred from the name; the sources checked here don't document it. |

Accessory Slots+ reads the slot count in many places, including the array sizes
set up in `Initialize`, `Save`, and `Load`. Any code that caches the count has to
handle it changing.

Three more `Settings` members appear in the collection. Their behaviour is inferred from how they're
called, not tested:

- `Settings.Initialized()` returns whether settings are ready. Stacks Up! checks it at the start of
  `Item\Item.cs`'s `Initialize()` and returns early if it's false.
- Xbox Controller Mod's `Settings.Clear()` in `LoadSettings()` is **not** tConfig's `Settings`. That
  mod's `XInput` class has its own static `Settings` dictionary, which shadows the tConfig name inside
  that class, so `Clear()` empties the mod's own dictionary. Don't read it as a tConfig call.
- `Settings.currentSetting` is a dictionary for the setting being edited in a menu. Xbox Controller
  writes `Settings.currentSetting["value"]` after a key press in the settings menu.

## Gore Textures Are Looked Up by Name

Every PNG in `Gore\` becomes a texture that you can fetch by its file name, without
the `.png`:

```csharp
// Gore\ACM_Button.png
texButton = Main.goreTexture[Config.goreID["ACM_Button"]];
```

Achievements uses this to give each achievement its icon. `Gore\AC_TERRARIA_BIOMEJUNGLE.png`
is fetched as `Config.goreID["AC_" + "TERRARIA_BIOMEJUNGLE"]`. The `AC_` prefix is
just part of the file name the mod chose, not a required format.

The same folder holds the sprites used for the mod's own UI in Advanced Crafting
Menu 2. The wiki's [Custom Wings](../tutorials/custom-wings.md) tutorial also puts
textures here.

## Networking Pattern

Accessory Slots+ and Achievements both keep data on the server and copy it to
clients. The pattern they follow is:

1. Declare message IDs as constants in `Global\World.cs`, e.g.
   `public const int MSG_ITEM = 1, MSG_ITEMPACK = 2, MSG_REQUEST = 3;`.
2. Send with `NetMessage.SendModData(modId, MSG_X, remoteClient, ignoreClient, parts...)`.
   `-1` means "everyone", so `-1, -1` sends to all players.
3. Handle messages in `NetReceive(int messageType, BinaryReader br)`, and branch on
   `Main.netMode`: `1` is a client and `2` is the server. Accessory Slots+ applies a
   change on the server, then re-sends it to everyone else with `ignoreClient` set to
   the sender.

Achievements' `ExternalAchieve` sends a message only when `Main.netMode == 1`, so a
client's unlock reaches the server. Server-only functions such as
`ExternalAchievePlayer` are described in the [Mod APIs reference](../reference/mod-apis.md).

## Cross-Mod Conventions

Mods can call each other's methods. These are the patterns the three mods use:

- **Handing over delegates.** Achievements calls
  `Codable.RunGlobalMethod("ModWorld", "ExternalInitAchievementsDelegates", ...)`
  and passes its own functions. Any mod that defines a method with that name
  receives them, and Accessory Slots+ uses this to register its own achievement. Accessory Slots+
  does the same for its accessory functions with `ExternalInitAccessoriesDelegates`.
  The full parameter lists are in the [Mod APIs reference](../reference/mod-apis.md).
- **Asking for a value.** `Codable.RunGlobalMethod` returns `true` when the method
  was found, and the result is in `Codable.customMethodReturn`. Achievements uses
  this to read `ExternalGetAccessorySlots` from Accessory Slots+. See
  [Codable.RunMethod & RunGlobalMethod](codable-runmethod.md).
- **Telling others a menu is open.** Advanced Crafting Menu 2 calls
  `Codable.RunGlobalMethod("ModWorld", "AnySinisterMenus", A)` with a
  `Dictionary<int,int> A` that has `A[0] = 0`. A mod with an open menu adds to
  `A[0]`, and ACM2 hides its recipe list while `A[0] > 0`. Achievements has a
  method with the same shape named `CustomGUIsOpen`, but none of the three mods
  calls that name, so it's either older or called by tConfig. This wiki doesn't
  verify which.

- **Asking for a phase or state value.** Boss HP Bar calls
  `Codable.RunGlobalMethod("ModWorld", "ExternalGetBossPhase", parts, name, centerPos, life, lifeMax, ret)`
  with `Object[] ret = new Object[]{null, null}`. A mod that knows the boss fills
  `ret[0]` with a phase index and `ret[1]` with the health fraction for that phase
  (0 to 1). Awesome Christmas defines the same method for its own bosses. Both mods
  handle only the bosses they know, so this only works if every mod that defines the
  method gets called. The sources checked here don't confirm that.
- **Matching names across a family of mods.** Advanced Crafting Menu 2 calls
  `Codable.RunGlobalMethod("ModGeneric", "ExternalACMSetCategoryTexture", customTex)`, and no
  mod in the folder defines that name. Final Cheat Menu 2 and Finaller Cheat Menu call four
  `ModGeneric` methods, `ExternalFCMSetCategoryTexture`, `...NPCCategoryTexture`,
  `...BuffCategoryTexture` and `...PrefixCategoryTexture`. Only the NPC one has a definition in the
  folder: Awesome Christmas defines `ExternalFCMSetNPCCategoryTexture(customTex, customCount)`.
  The other three calls return `false` and do nothing unless some other mod defines them. Method
  names have to match exactly on both sides.
- **Max health and mana.** Final Cheat Menu 2, Finaller Cheat Menu and Achievements call
  `Codable.RunGlobalMethod("ModWorld", "ExternalGetMaxHealth")` and `"ExternalGetMaxMana"`, with
  fallbacks of 400 and 200. No mod in the folder defines either name, so the fallbacks are what
  run here.

## See also

- [Basic Item tutorial](../tutorials/basic-item.md) - the first mod, from folder to in-game item.
- [Using Codable.RunMethod, RunGlobalMethod & More](codable-runmethod.md) - calling methods across mods, and `#INCLUDE`.
- [Classes & Hooks reference](../reference/classes/tconfig-classes.md) - every hook for each class.
- [Mod APIs reference](../reference/mod-apis.md) - the functions Accessory Slots+ and Achievements expose to other mods.
