# Mod Implementation Strategies

How each mod in the ModPacks folder is built, in alphabetical order, and where the
approaches differ. This is a companion to [How a tConfig Mod Is Put Together](mod-anatomy.md),
which covers the shared conventions; this page covers the choices individual mods make.

Mods covered: Awesome Christmas, BaseMod, Boss HP Bar, Caster, tlcmod-1.1.

**Not covered:** Accessory Slots+, Achievements, Advanced Crafting Menu 2, and Avalon v1
are no longer in the ModPacks folder, so they can't be re-checked here. The earlier
review of them is in [mod-anatomy.md](mod-anatomy.md) and [mod-apis.md](../reference/mod-apis.md).

---

## Awesome Christmas

**Shape:** a large content mod. Items, a buff, a custom GUI, world data, and a
firework particle system, all in one mod.

- **Code style:** bare members in `Global\`, `Item\`, and `Buff\` files, like most mods here.
  No namespace.
- **Content:** items are mostly `.ini`. Code files are added where behaviour is needed:
  `Present.cs` (gift boxes), `Ice Pendant.cs` and `Ice Ring.cs` (accessory-style
  `Effects` with `CanRefuel`/`Refuel`), `Iron Shovel.cs` (`UseItem`, `HoldStyle`, `UseStyle`,
  and its own tile-digging helpers), `Needlessly Large Icicle.cs` (`DamageNPC`).
- **Gift pattern:** the present stores another item inside itself. It saves that item with
  its own `ItemSave`/`ItemLoad` pair, shows the sender's name with `AffixName`, and hands the
  gift over from `InvRightClicked`. This is the only mod read here that stores an item inside an item.
- **Loot tables:** `Blue Christmas Present.cs` uses `ModGeneric.WeightedRandom<Item>` to pick
  rewards from a weighted list.
- **World data:** `Global\World.cs` keeps a set of locked tile positions (`Lock`, `Unlock`,
  `IsLocked`) and saves them in `Save`/`Load`, so the state survives a restart.
- **Particles:** fireworks are a class hierarchy in `Global\` (`Firework`, `FireworkCircleSprayer`,
  `FireworkTwoWave`, `Spark`). Each one overrides `DrawProjectile`, `Draw` and `PostKill`,
  so the projectile's look comes from code, not from `.ini` settings.
- **Custom GUI:** `GuiSpitter.cs` is an `Interfaceable` used as an item-slot window, with
  `PreDrawSlot`, `CanPlaceSlot`, `PlaceSlot`, and `DropSlot`. The same callbacks used by
  Accessory Slots+ in the earlier review.
- **Settings:** one `bool` (`snow`). `Generic.cs` reads it through a property,
  `genMoreSnow`, which wraps `Settings.GetBool("snow")`.
- **Interop:** defines `ExternalInitAchievementsDelegates` (receives achievement functions),
  `ExternalGetBossPhase` (boss health for Boss HP Bar), and
  `ExternalFCMSetNPCCategoryTexture` (the texture hook that Final Cheat Menu 2 and Finaller
  Cheat Menu call; see [mod-anatomy.md](mod-anatomy.md)).
- **Hooks used:** `Initialize(int)`, `Save`/`Load`, `NetReceive`, `PlayerConnected`,
  `UpdateWorld`, `PostDrawTiles`, `PreLightTiles`, `PostDrawBackground`, `PreDrawInterface`,
  `SaveAndQuit`, and `PreKill` (Divine Stone of Returning Soul is used on death).

## BaseMod

**Shape:** a **library**, not a content mod. It contains no items or NPCs (its only
non-code files are a Photoshop template and two PNGs). Other mods are meant to use its helpers.

- **Code style:** one of seven mods in the collection that declare C# namespaces (the others are Xbox Controller Mod, Portal Gun, Magic Mirror Hotkey, Mystic Horizons, Gamepad Mod, and Xbox Controller). BaseMod is the one that is entirely written this way: `namespace BaseMod`,
  `using` lines, and full classes. It compiles to `BaseMod.dll`, which is the standard
  way to ship shared code.
- **Helper classes:** `BaseAI` (zombie, eye and slime AI, pathing helpers, tracing,
  projectile firing), `BaseDrawing` (afterimages, held sword and gun drawing, player texture
  placement), `BaseGeneric` (item checks, money, armor and accessory checks, unit conversions),
  `BaseTile`, `BaseUseStyle`, `BaseWorldGen`, `BaseConstants`, and `BasePathManager`
  (moves an NPC along a linear or Bezier path).
- **Gore generation:** `BaseGoreGen` builds gore chains. `Parse` reads a named definition,
  `ColorCodec` pairs a colour with a tile or wall type, and `GenerateGoreChain` places the
  pieces. The exact input format wasn't traced.
- **Networking:** `ModWorld.Initialize(int index)` stores the mod's index, and
  `SendBaseNetMessage` wraps `NetMessage.SendModData`. `NetReceive` branches on message numbers
  (for example `0` syncs projectile hostility), so each message has a fixed meaning.
- **Calling other mods:** `BaseReferencer` wraps `Codable` in typed helpers
  (`RunMethodBool`, `RunMethodInt`, `RunMethodFloat`, `RunMethodVoid`, and so on). It also
  looks up mod content by name, using `GetStaticCodableItem`, `GetStaticCodableNPC` and
  `GetStaticCodableProjectile`. This is the typed version of the pattern in
  [Codable.RunMethod & RunGlobalMethod](codable-runmethod.md).
- **Consumers:** no other mod in the folder references `BaseMod`, so the users of this
  library are outside the folder.

## Boss HP Bar

**Shape:** a UI mod. It changes nothing in the game except drawing a health bar for bosses.

- **Code style:** bare members, with `#INCLUDE` pulling in other files in `Global\`.
- **Settings:** a `choice` setting (`style`), read with `Settings.GetChoice("style")` in
  `OSIBossHPBar.Register`. This is the only use of the `choice` type in the folder.
- **Setting-to-code link:** the `style` value is used in `DrawOnScreen`, but textures are set up
  in `ModWorld.Initialize` from the constant `ModGeneric.INTERFACE_TYPE`, which is hardcoded to
  the bottom bar. The two may not agree for the circular style. This is observed in the code and
  wasn't tested in game.
- **Drawing:** a screen overlay (`OnScreenInterface`, registered in `RegisterOnScreenInterfaces`)
  that draws every frame. The horizontal bar uses 1-pixel gradient textures built in code
  (`Texture2D.SetData`). The circular bar draws into a `RenderTarget2D` with a stencil and uses
  `PolygonShape` to triangulate the shape. The circular textures come from gore images
  (`BossBar1_0`, `BossBar1_1`, `BossBar1_p0`...).
- **Grouping bosses:** `NPCInst` merges multi-part bosses into one entry. It collects the NPC
  `parts` and recalculates life and maximum life, and a `separateLife` flag handles bosses whose
  parts have their own health. `GetActualNPCs` finds the active NPCs to group.
- **Phases:** the bar asks other mods for boss phases with
  `RunGlobalMethod("ModWorld", "ExternalGetBossPhase", ...)`. It passes an `Object[] ret`, and the
  mod fills in the phase index and health fraction. Awesome Christmas implements this for its own
  bosses.

## Caster

**Shape:** a framework, not just content. It includes a spell engine, its own networking,
and a controller NPC.

- **Code style:** bare members, with relative `#INCLUDE` paths such as
  `#INCLUDE "../Spell/Lib/Include.cs"`. The `Spell/Lib` folder is a library inside the mod.
- **Spell model:** three abstract base classes:
  - `SpellBook`: how one spell is cast. It defines `NewTarget`, `NewSpell`, `CanCast`, and a
    cooldown in milliseconds from `Environment.TickCount`.
  - `Spell`: a live spell in the world. It defines `AI(float)`, `Draw`, `NetReceive`, and `GetData`,
    and sends updates with `SendData`.
  - `SpellTarget`: how the player aims. Circle, wide-line, and static-point targets are included.
- **Engine:** `SpellEngine` ticks every live spell, then checks the held item. When the player
  uses an item bound to a spell book and isn't on cooldown, the engine starts casting. Bindings
  are made by item name in `CustomSpells.Bind` (`BindSpell(book, "Rune Release")`). One
  binding (`Shadow Bolt`) is commented out there.
- **Items:** the spell items are thin `.ini` files (`Energy Ball.ini` sets `useStyle=5` and has a
  `[Recipe]`). The behaviour is not in the item code; it's in the engine and the spell books.
- **Networking:** single player and multiplayer are separated with `ModWorld.isSinglePlayer` and
  `isServer`. In multiplayer, the client sends the cast with `NetUseSpell`. The cursor position
  is sent on every `UpdatePlayer` tick, so other clients can see where each player aims.
- **Controller NPC:** `Initialize()` spawns a `Core` NPC with `NPC.NewNPC`, and
  `ModWorld.Core` is the controller. `Core.cs` is called from the world hooks, and `Core.ini`
  sets `townNPC=True`, `friendly=False`, and `damage=0`.
- **Config and indexes:** `MOD_INDEX = Config.mods.IndexOf("Caster")` gives the mod's network
  index. This is the alternative to the `modId` argument described in
  [mod-anatomy.md](mod-anatomy.md).
- **Extras:** `PSD\` holds Photoshop source files for the targeting visuals. They aren't loaded.
  `Yorai Notes About this.txt` credits the author.

## tlcmod-1.1

**Shape:** a content port, not a framework. It's a tracked git repository that ports
Terraria Legacy content into tConfig, with a README that tracks progress.

- **Progress tracking:** each folder has a `README.md` table with three columns (Sprite,
  Code) and ✅/❌ marks. `Item`, `NPC`, `Projectile`, `Buff`, `Gore`, and `Global` all have one.
  `Global` is marked "Only for 1.2", so most of that folder is still unported.
- **Mostly `.ini`:** most items have only an `.ini`. A `.cs` file is added when there's behaviour
  to write, which keeps simple items data-only:
  - Passive effects: `Effects(Player)`. Examples are `Dragon Mask.cs`, `Titan Helmet.cs`,
    and `Spectral Armor.cs`.
  - Set bonuses: `SetBonus(Player)`, in `Dragon Breastplate.cs`, `Spectral Armor.cs`, and
    `Titan Mail.cs`.
  - Weapon effects: `Tizona.cs` uses `UseItemEffect` for dust and `DamageNPC` to add a bleed
    buff with `npc.AddBuff(30, 420)`.
  - Summoning: `Suspicious Looking Skull.cs` uses `CanUse` to check the time of day and no
    existing NPC, then `UseItem` spawns it with `NPC.SpawnOnPlayer`.
  - Drawing: `Soul of Blight.cs` uses `PreDrawItem` to scale the item by `Main.essScale`.
- **Static versus instance:** `Valentine Ring.cs` declares `public static void Effects(Player)`,
  while the other effect files use an instance method. Both forms appear in the folder, so
  the difference isn't a bug to fix; it's a style inconsistency to be aware of.
- **Projectiles:** the projectile code is split from the item. For example, `Spectral Arrow.ini`
  sets `aiStyle=1` and the stats, while `Spectral Arrow.cs` supplies its own `AI`, `DamageNPC`,
  and `DamagePVP`.
- **NPC code is partly ported:** `Dragon Hornet.cs` has an `AI` method copied from Avalon, and its
  comment says "will need to be tweaked". `SpawnNPC` is commented out in several files, so the
  spawn rules aren't active yet. `Shadow Slime.cs` has only a `NPCLoot` that spawns dust.
- **Build output:** a `tlcmod-1.1.dll` sits in the mod folder, the same `.dll` pattern as the
  other mods.

---

## Comparison

| Topic | Awesome Christmas | BaseMod | Boss HP Bar | Caster | tlcmod-1.1 |
|---|---|---|---|---|---|
| **Type** | Content mod | Library | UI mod | Framework + content | Content port |
| **Code style** | Bare members | `namespace` + `using` + classes | Bare members | Bare members | Bare members || **Items** | Mostly `.ini`, code for behaviour | None | None | Thin `.ini`, logic in engine | Mostly `.ini`, code for behaviour |
| **Settings** | `bool` via property | None | `choice` | Not used | Not used |
| **Custom GUI** | `Interfaceable` slot window | Not used | `OnScreenInterface` | `Core` NPC interface | Not used |
| **Custom drawing** | Firework class hierarchy | Afterimages, held items | Gradient textures, render target | Target visuals | Item and projectile draw code |
| **Persistence** | Nested item save, world lock list | None seen | None seen | Spell state via `GetData` | None seen |
| **Networking** | Message IDs in `NetReceive` | Message IDs, wrapper method | None seen | Engine, per-tick cursor | None seen |
| **Calling other mods** | `RunGlobalMethod`, delegates | Typed `Codable` wrappers | `RunGlobalMethod` | None seen | None seen |
| **Mod index** | `Initialize(int)` | `Initialize(int)` | `Initialize(int)` | `Config.mods.IndexOf` | None seen |

## See also

- [How a tConfig Mod Is Put Together](mod-anatomy.md) - the shared folder and class conventions.
- [Mod APIs](../reference/mod-apis.md) - the functions Accessory Slots+ and Achievements expose.
- [Using Codable.RunMethod, RunGlobalMethod & More](codable-runmethod.md) - the cross-mod calling mechanism.
