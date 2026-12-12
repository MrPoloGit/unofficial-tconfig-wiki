# tConfig Classes & Hooks Overview

tConfig allows you to write code that is called into from various parts of the game. This page lists all of the hooks (methods) you can define for each class, organized by the class they belong to.

This reference was last updated for tConfig v0.35.1. Some hooks documented in the original wiki source were marked as "crossed out" (not yet implemented in that version); that formatting was lost when this page was migrated, so treat any hook here as a best-effort snapshot rather than a guarantee it exists in every tConfig build - check your installed version's changelog if a hook doesn't seem to work.

## ModWorld Networking

Defined in `Global\World.cs`:

- `void NetReceive(int msg, BinaryReader reader)` - Called when a net message is received for this ModWorld class.
- `void NetSend(int msg, BinaryWriter writer)` - Called when a net message needs to be sent.
- `void PlayerConnected(int playerID)` - Called on the server when a player connects.
- `void SyncPlayers()` - Called on the server when a player joins, and periodically afterwards.
- `void NetReceiveIntercept(messageBuffer msgBuffer, int b, int start, int length, ref int num)`
- `void NetSendIntercept(int num, ref int num2, ref int num3, int msgType, int remoteClient, int ignoreClient, string text, int number, float number2, float number3, float number4, int number5)`

To send a message with `NetSend`, call `NetMessage.SendData` with `100` as the `msgType`, and the mod index plus your own message ID passed as parameters.

Another, much easier way to send a message is the `NetMessage.SendModData()` method. You can pass in basic data types and it will automatically write them into the networking stream appropriately:

```csharp
void SendModData(int modIndex, int msgID, int remoteClient = -1, int ignoreClient = -1, params object[] parameters)
```

A multiplayer PVP mod once demonstrated these networking capabilities in practice, but the original download link for it is no longer available.

## Global Classes

`ModWorld` and `ModPlayer` classes are defined in `Global\World.cs` and `Global\Player.cs` respectively. Both support the following common hooks:

- `void Save(BinaryWriter writer)` - Save data to the player or world.
- `void Load(BinaryReader reader, int version)` - Load data associated with the player or world.
- `void Initialize(...)` - Called when the world or player is loaded. It is highly recommended that you write this method for resetting variables. If you don't, switching to a different world or player could result in unexpected behavior. The signature differs by class: `ModWorld` takes `Initialize(int modIndex)`, where the `modIndex` value is required for networking purposes; `ModPlayer` takes no parameters, `Initialize()` (Experience's `Global\Player.cs` uses `Initialize(int ModIndex)`, untested). Accessory Slots+, Achievements, Boss HP Bar, and Awesome Christmas use the `int` form for `ModWorld`. Caster's `ModWorld.Initialize()` takes no parameters and gets its index from `Config.mods.IndexOf("Caster")`.

## ModWorld

Defined in `Global\World.cs`.

### Interface-related hooks

- `void PostDraw(SpriteBatch SP)` - Called every tick, after the default drawing method.
- `void PreDrawInterface(SpriteBatch SP)` - Called before the interface is drawn.
- `void PreDrawTiles(SpriteBatch SP, bool solidOnly)`
- `void PostDrawTiles(SpriteBatch SP, bool solidOnly)`
- `void PreLightTiles(SpriteBatch SP)`
- `void PostLightTiles(SpriteBatch SP)`
- `bool PreDrawLifeHearts(SpriteBatch SP)` - return `true` to draw the player's life hearts regularly, `false` to skip.
- `bool PreDrawManaStars(SpriteBatch SP)` - return `true` to draw the player's mana stars regularly, `false` to skip.
- `bool PreDrawBubbleBar(SpriteBatch SP)` - return `true` to draw the player's bubble bar regularly, `false` to skip.
- `bool PreDrawBuffsList(SpriteBatch SP)` - return `true` to draw the player's buff icons regularly, `false` to skip.
- `bool PreDrawTrashItem(SpriteBatch SP)` - return `true` to draw the trash slot regularly, `false` to skip.
- `bool PreDrawInventoryTitle(SpriteBatch SP)` - return `true` to draw "Inventory" on top of the inventory, `false` to skip.
- `bool PreDrawInventorySlots(SpriteBatch SP)` - return `true` to draw the player's inventory, `false` to skip.
- `bool PreDrawHotbarLock(SpriteBatch SP)` - return `true` to draw the lock on the left of the quickbar normally, `false` to skip.
- `bool PreDrawNPCHouseToggle(SpriteBatch SP)` - return `true` to draw the house icon that switches to NPC housing normally, `false` to skip.
- `bool PreDrawNPCHousingMenu(SpriteBatch SP)` - return `true` to draw housable NPCs in the list normally, `false` to skip.
- `bool PreDrawPlayerEquipment(SpriteBatch SP)` - return `true` to draw player equipment item slots, `false` to skip.
- `bool PreDrawAvailableRecipes(SpriteBatch SP)` - return `true` to draw the recipe list normally, `false` to skip.
- `bool PreDrawInventoryCoins(SpriteBatch SP)` - return `true` to draw the coin slots normally, `false` to skip.
- `bool PreDrawInventoryAmmo(SpriteBatch SP)` - return `true` to draw the ammo slots normally, `false` to skip.
- `bool PreDrawNPCShop(SpriteBatch SP)` - return `true` to draw an NPC's shop normally, `false` to skip.
- `bool PreDrawChestButtons(SpriteBatch SP)` - return `true` to draw the quick buttons on the side of a chest menu normally, `false` to skip.
- `bool PreDrawChestSlots(SpriteBatch SP)` - return `true` to draw chest slots of a chest normally, `false` to skip.
- `bool PreDrawInformationTexts(SpriteBatch SP)` - return `true` to draw informative texts such as a clock or GPS item's tooltip, `false` to skip.
- `bool PreDrawEscapeButtons(SpriteBatch SP)` - *undocumented* (likely follows the same return-true/false pattern as the other `PreDraw*` hooks above).
- `bool PreDrawHotbarInventory(SpriteBatch SP)` - return `true` to draw the hotbar out of inventory normally, `false` to skip.
- `bool PreDrawDeathText(SpriteBatch SP)` - return `true` to draw "You were Slain..." on screen normally, `false` to skip.
- `bool PreDrawLifeText(SpriteBatch SP)` - return `true` to draw the life-text mouseover for health when hovering the mouse over hearts, `false` to skip.
- `bool PreDrawManaText(SpriteBatch SP)` - return `true` to draw the mana-text mouseover for mana when hovering the mouse over stars, `false` to skip.
- `void PreDrawWalls(SpriteBatch SP)` - drawn before walls.
- `void PostDrawWalls(SpriteBatch SP)` - drawn after walls.
- `void PreDrawWater(SpriteBatch SP, bool background)` - called before water is drawn.
- `void PostDrawWater(SpriteBatch SP, bool background)` - called after water is drawn.
- `void PreDrawBackground(SpriteBatch SP)` - called before drawing the background (even the sky).
- `void PostDrawBackground(SpriteBatch SP)` - called after drawing the background (for whatever reason).
- `void PreDrawTiles(SpriteBatch SP)` - called before tiles are drawn.
- `void PostDrawTiles(SpriteBatch SP)` - called after all tiles are drawn.
- `void PreDrawItemInSlot(SpriteBatch SP, Color SlotColor, Item I, Vector2 Pos, float ItemScale, ref bool LetDraw)` - used to register ItemSlotRender layers.
- `void PostDrawItemInSlot(SpriteBatch SP, Color SlotColor, Item I, Vector2 Pos, float ItemScale, bool DidDraw)` - used to register ItemSlotRender layers.

### Other ModWorld hooks

- `bool PreHitWire(int x, int y)` - called when `HitWire()` is called. Return `true` to execute the normal hitwire function, `false` otherwise.
- `void OnSetup()` - called right before the `RegisterOnScreenInterfaces` hook; used for adding listeners for a portion of tConfig's hooks. Not recommended for beginners.
- `void UpdateWorld()` - Called every tick, at the end of the default `UpdateWorld`, before the custom tile update.
- `void PreUpdate(GameTime gametime)` - the first thing called in the game's `Update` method.
- `void PostUpdate()` - called after the game update, right before `Draw`.
- `Vector2 TileCollision(Vector2 Result, Vector2 Position, Vector2 Velocity, int Width, int Height, bool fallThrough, bool fall2)` - return `Result` to not override the original `TileCollision` method, otherwise return anything else.
- `void CraftItem(Recipe R, Item I, bool NewStack)` - called whenever an item is crafted, letting you run code on it at the moment of crafting (for example, logging whether you crafted it yourself, or engraving your name into it).
- `bool SaveAndQuit()` - Defined by Awesome Christmas, which sets a flag and returns `true`. This wiki doesn't document when tConfig calls it or what returning `false` does.
- `int OverrideItemRemove()` - return `0`-`199` to choose which item to replace when the world contains too many items, or return anything else if you removed items from the world manually and want tConfig to find the first available free slot.

## ModPlayer

Defined in `Global\Player.cs`.

- `void UpdatePlayer(Player player)` - Called every tick.
- `void CreatePlayer(Player player)` - Called when a Player instance is created. This is where it sets the player's default starting items.
- `void PreUpdatePlayer(Player player)` - Called every tick, before the effects from items and buffs are applied.
- `void DealtPVP(Player source, ref int damage, Player target)` - PvP hook called when the player damages another player; see the Item-section entry for `DealtPVP`. Achievements' `Global\Player.cs` uses `ref int damage` here, while the Item-section version below takes a plain `int`. Check which one your tConfig build expects.
- `bool PreQuickHeal(Player P)` - Return `true` to call the regular Quick Heal, `false` otherwise.
- `bool PreQuickMana(Player P)` - Return `true` to call the regular Quick Mana, `false` otherwise.
- `bool PreQuickGrapple(Player P)` - Return `true` to call the regular Quick Grapple, `false` otherwise.
- `bool PreKill(Player P, double Damage, int hitDirection, bool pvp, string deathText)` - Return `true` to let the player die normally, `false` otherwise (can be used for second-chance items, or special death events).
- `void PostKill(Player P, double Damage, int hitDirection, bool pvp, string deathText)` - Called after a player has died.
- `void BeforeHurt(Player P, ref bool LetHurt, ref bool PlaySound, ref bool GenGore, ref int TheDamage, ref int HitDirection, bool pvp, bool quiet, ref string DeathText, ref bool Crit, ref float CritMultiplier)`
  - Set `LetHurt` to `false` to stop `Hurt` from running its method after your code.
  - Set `PlaySound` to `false` to avoid the player sound on being hurt.
  - Set `GenGore` to `false` to stop the player from emitting blood on hit.
  - Tip: you can check `DeathText` to try to understand the current damage source.
- `void AfterHurt(Player P, ref double ParsedDamage, int hitDirection, bool pvp, bool quiet, string deathtext, bool Crit, float CritMultiplier)` - lets you control what the `Hurt` method outputs.
- `void ModifyPlayerDrawColors(Player P, bool OverrideFire, ref float r, ref float g, ref float b, ref float a)` - Lets you change the color multipliers of a player. All values start at `1f`. `overrideFire` is `false` by default; if set to `true`, your changes occur even if the player is on fire (where it would usually be reset to 1 again). Example: a poisoned player has the red and blue scales lowered a bit.
- `bool OverrideWingDraw(Player P, SpriteBatch SP)` - return `true` to still draw normal wings, `false` otherwise. Called before the original wing draw.
- `void DrawBeforeWings(Player P, SpriteBatch SP, ref bool LetDraw, ref Color Armor)`
- `void DrawAfterWings(Player P, SpriteBatch SP, ref Color Armor)`
- `void DrawBeforeSkin(Player P, SpriteBatch SP, ref bool LetDraw, ref Color Skin)`
- `void DrawAfterSkin(Player P, SpriteBatch SP, ref Color Skin)`
- `void DrawBeforeBody(Player P, SpriteBatch SP, ref bool LetDraw, ref Color Skin, ref Color Undershirt, ref Color Shirt, ref Color Armor)`
- `void DrawAfterBody(Player P, SpriteBatch SP, ref Color Skin, ref Color Undershirt, ref Color Shirt, ref Color Armor)`
- `void DrawBeforeLegs(Player P, SpriteBatch SP, ref bool LetDraw, ref Color Legs, ref Color Shoes, ref Color Grieves)`
- `void DrawAfterLegs(Player P, SpriteBatch SP, ref Color Legs, ref Color Shoes, ref Color Grieves)`
- `void DrawBeforeHead(Player P, SpriteBatch SP, ref bool LetDraw, ref Color Skin, ref Color EyeWhite, ref Color Eye, ref Color Hair, ref Color Helm)`
- `void DrawAfterHead(Player P, SpriteBatch SP, ref Color Skin, ref Color EyeWhite, ref Color Eye, ref Color Hair, ref Color Helm)`
- `void DrawBeforeShooting(Player P, SpriteBatch SP, ref int shootOff, Vector2 ShootCenter)`
- `void DrawBeforeArms(Player P, SpriteBatch SP, ref bool LetDraw, ref Color Skin, ref Color Undershirt, ref Color Shirt, ref Color Armor)`
- `void DrawAfterArms(Player P, SpriteBatch SP, ref Color Skin, ref Color Undershirt, ref Color Shirt, ref Color Armor)`
- `void DrawBeforeWeapon(Player P, SpriteBatch SP, ref bool LetDraw, ref Color Weapon)`
- `void DrawAfterWeapon(Player P, SpriteBatch SP, ref Color Weapon)`
- `void AdjTiles(Player P)` - lets players modify the `adjTiles` array every frame (usable from ModPlayer, and callable from items too). Note: despite the array being named `adjTiles`, the hook itself is named `AdjTiles` (plural) - confirmed against Avalon's `Global\Player.cs`, which is the only real-world implementation found; a prior revision of this page spelled it `AdjTile` (singular), which does not match any working mod and will not be called by tConfig.
- `void PreQuickBuff(Player P)`
- `bool PreDraw(Player player, SpriteBatch sp)` - Defined in `Global\Player.cs` by Revisory (returns `bool`). The folder doesn't show what the return value does for ModPlayer (untested); the Item section's `PreDraw` takes `(Player P, SpriteBatch SP, ref bool LetDraw)` instead.
- `void FrameEffect(Player P)` - Defined in `Global\Player.cs` by YYY LOCKON. Same signature as the Item-section hook of this name; whether ModPlayer receives it is untested.
- `void PostDraw(Player P, SpriteBatch SB)` - Defined in `Global\Player.cs` by Project-1.1. Same signature as the Item-section hook; whether ModPlayer receives it is untested.
- `bool HeldItemEffects(Player P)` - Called on items the player has equipped, on buffs, and on the held item and the player itself. Return `false` to negate held vanilla item effects such as candle lights or torch lights.

### Useful method calls or variables

- `int player.HasBuff(string buffname)` - returns the buff index of the requested buff, or `-1` if not found.

### Notes

- These methods are called between every draw part; the order they are listed here is the chronological order in which they're called.
- `Color` params are used to modify the colors of the drawn materials (letting you draw colored armors).
- `DrawBeforeShooting` only applies to items with `useStyle` 5, and lets you modify the position in which they are held (useful for machine guns, sniper rifles, shotguns, etc).
- All of the `DrawBefore`/`DrawAfter` hooks can be called from the player themself, their equipped armor, and their buffs.

### tConfig Custom Properties

| Name | Type | Description |
|---|---|---|
| baseGravity | float | Base gravity effect to apply to player |
| maxGravity | float | Maximum gravity effect to player (probably allows faster max falling speed, more fall damage) |
| baseSpeed | float | Base player speed with no buffs |
| baseSpeedAcceleration | float | Base player acceleration with no buffs |
| baseSlideFactor | float | *undocumented* |
| baseMaxSpeed | float | *undocumented* |
| MaximumMaxSpeed | float | *undocumented* |

## ModGeneric

Defined in `Global\Generic.cs`.

- `void OnLoad()` - Called after mods and content are loaded. Can be useful for loading texture packs.
- `void OnUnload()` - useful for unloading content if you like to keep things super clean.
- `void UpdateSpawn()` - Global method for changing spawn rates and various things. The mods checked for this page (Final Cheat Menu 2, Jensen's Moon Mod, Poro's MWNN Mod) all define it with no parameters; older notes showed `UpdateSpawn(Player P)`. You can access variables such as `NPC.spawnRate` and `NPC.maxSpawns`.
- `void ModifySpawnList(List<int> PossibleSpawns)` - modify the list to change what can be rolled for spawning.
- `void ServerCommand(string text)` - use this to add server commands by reading the text sent to them. The method is called before the actual regular text parsing and does not stop it.
- `void checkXMas()` - the regular method is skipped if this method is found.
- `bool ItemMouseText(SpriteBatch SP, string cursorText, int rare, byte diff, string[] arr, bool[] arr2, bool[] arr3)` - allows changing item tooltip text entirely. Return `true` to draw the normal text, or `false` to skip it and draw your own.
- `bool OverrideMenuSelection(int previousFocus, int choicesAmt, Main main)` - Return `true` to override menu choice handling, `false` to run this code along normal choices.
- `void PostDrawMenu(Main main, SpriteBatch SP)` - draw things over the menu, or even make your own menu.
- `void LoadCustomRecipes()`
- `void OnRecipeRefresh()`

Most mods don't define `Initialize`/`Save`/`Load` on `ModGeneric`. Never Enough Devices defines `public void Initialize()` in `Global\Generic.cs`, which sets timer textures; nothing in that mod calls it, so tConfig may be calling it (untested).

## Interfaces

Interfaces are defined through a class called `InterfaceObj`. They can include item slots and text-based buttons. Callback methods are defined using an interface called `Interfaceable`.

### Interfaceable

- `bool DropSlot(int slotNum)` - Called when the interface is closed. Return `true` if you want the item in the slot to be dropped, `false` otherwise.
- `void ButtonClicked(int buttonNum)` - Perform an action when the specified button is clicked. Called only if the button is defined to be clickable.
- `bool CanPlaceSlot(int slotNum, Item mouseItem)` - return `true` to let the player place/pick up an item in the specified slot. `mouseItem` is the item currently held by the mouse.
- `void PlaceSlot(int slotNum)` - Perform some action after an item has been placed or taken from the specified slot.
- `void PostDraw(SpriteBatch SP)` - called after the interface is drawn.
- `bool PreDrawSlot(SpriteBatch SP, int slot)` - called before the slot is drawn; the counterpart to `PostDrawSlot` below. Return `true` to let the slot draw normally, `false` to skip the default drawing (useful for swapping the slot's background texture/scale before it's drawn, as Avalon's `Global\GuiAccessorySlots.cs` does). Not previously documented anywhere on this wiki.
- `void PostDrawSlot(SpriteBatch SP, int slot)` - called after the slot is drawn.

Not part of the interface, but called reflectively (so it's optional):

- `void SlotRightClicked(int slot)` - overrides the behavior of right-clicking an item slot.

### Creating an Interface

To actually build the interface, spawn an instance of the `InterfaceObj` class. For NPCs, set `Config.npcInterface` to the `InterfaceObj` object. The `InterfaceObj` class consists of:

- Constructor: `public InterfaceObj(Interfaceable item, int slotCount, int buttonCount)` - takes the `Interfaceable` object that handles callbacks, and integers for allocating space.
- `void SetLocation(Vector2 vect)` - Used for tiles; set the location of the tile here, so it knows to close the interface when you move a certain distance away.
- `int AddText(string text, int x, int y, bool clickable, float scale=1f)` - Add a text button to the screen at the specified location. If `clickable` is `true`, it will call `ButtonClicked()` on the interfaceable object.
- `int AddItemSlot(int x, int y)` - Adds an item slot at the specified location.

Example (from the Examples mod):

```csharp
Config.npcInterface = new InterfaceObj(new EnchantInterface(), 3, 3); // Pass along this code instance, and the # of item slots you want to use
Config.npcInterface.AddItemSlot(150, 250);
Config.npcInterface.AddItemSlot(230, 250);
Config.npcInterface.AddItemSlot(190, 300);
Config.npcInterface.AddText("Enchant:", 130, 230, false, 0.9f);
Config.npcInterface.AddText("Rune:", 225, 230, false, 0.9f);
Config.npcInterface.AddText("Result:", 140, 310, false, 0.9f);
```

## Item

Methods in an `Item\Item.cs` file (the mod-wide file) apply to **every** item in that mod, not one. Per-item methods go in `Item\<ItemName>.cs`. Accessory Slots+ puts `AccCheck` in `Item\Item.cs` and Achievements puts `PostItemCheck` there. See [How a tConfig Mod Is Put Together](../../guides/mod-anatomy.md).

**For everything:**

- `void Initialize()`
- `void PreItemCheck(Player player)` - The per-item counterpart to `PostItemCheck`. Some mods use a two-argument version, `PreItemCheck(Player P, int i)` (YYY Improved Mannequins, YYY DW 2), so check which one your build expects. YYY DW 2 writes its two-argument version in `Item\Item.cs`, which forwards the call to a `static` `ModPlayer.PreItemCheck(P, PID)` in `Global\Player.cs`. Poro's MWNN Mod (`Junkyard\Blade of Shadows1.cs`) and Silpm Mod (`Item\Adamantite Glaive.cs`) define it in item files. Poro's version sets `controlUseItem` and returns early in one branch. The exact timing isn't documented here.
- `void PostItemCheck(Player player, int playerID)` - Defined in `Item\Item.cs`. Achievements uses it to check whether the player is holding certain items, such as the Magic Mirror, and returns early unless `player.whoAmi == Main.myPlayer`. The exact timing isn't documented here.
- `void Save(BinaryWriter writer)` - Saves data, for either the world or the player. Also used to transfer data in multiplayer.
- `void Load(BinaryReader reader, int version)` - Loads data for the world or the player. Also used to transfer data in multiplayer. Phantasmagorical Amplification's item files use the one-argument `void Save(BinaryWriter writer)` and `void Load(BinaryReader reader)`, and nothing in that mod calls them directly, so tConfig may accept the shorter form (untested).
- `void PlayerGrab(Player player, int playerID, int itemIndex)` - Called when the item collides with the player. This is where health or mana crystals give the player health/mana, and normal items go into the player's inventory. Defining this method overrides the default behavior for normal items. `itemIndex` is the index into the `Main.item[]` array.
- `bool OverrideItemGrab(Player P, int PlayerID, int ItemIndex)` - return `false` to call normal grabbing, otherwise `true`.
- `bool OverrideItemVacuum(Player P, int PlayerID, int ItemIndex)` - return `true` to let the item be vacuumed even if you don't have enough inventory space (should be used with `PlayerGrab` or `OverrideItemGrab`).
- `bool UpdateItem(int itemindex, ref bool LetUpdate, ref int MovementType, ref int LavaImmunity)` (Item Manager uses this form.) ZZZ WORLD SELF STACK instead defines `bool UpdateItem(Item I)` in `Item\Item.cs`, with one argument. Which form tConfig calls isn't documented here.
  - You can set `LetUpdate` to `false` to make the item not update naturally.
  - You can set `MovementType` to `0` (default) for normal behavior, `1` for floating movement like soul items, or anything else for neither.
  - You can set `LavaImmunity` to a value less than 0 to make the item always perish in lava, or greater than 0 to never perish in lava (0 is the default, where only rare items don't perish in lava).
- `void PreDrawItem(SpriteBatch SP, Item I, Color DrawAlpha, ref float Scale)` - used to make an item draw in special ways, such as changing size per frame (can be used to make a soul-like effect without a `pretendType`).
- `bool PreShoot(Player P, Vector2 ShootPos, Vector2 ShootVelocity, int projType, int Damage, float knockback, int owner)` - return `true` to let the custom item shoot normally, `false` otherwise.
- `bool InvRightClicked(Player P, int playerID, int slot)`
- `MouseTip[] UpdateTooltip()` - Return an array of new lines of text to add to the tooltip.
- `void PostPrefix(int prefixID)` - Called right after an item has its prefix set.
- `bool OverridePrefix(int prefixID)` - Specifying this method overrides prefix behavior entirely.
- `CustomProjectile SpawnProjectile(Projectile p)` - Return a `CustomProjectile` class whose methods will be registered to the projectile.
- `void RegisterProjectile(Projectile p)` - Allows you to manually register delegates to the projectile if you wish to do so.
- `void ModifyPrefixList(WeightedRandom<int> validPrefixes)` - allows you to control the list of prefixes that can be given to your item.

**For usable items (consumables, weapons):**

- `void UseItem(Player player, int playerID)` - Note: `UseItem` is not called if a projectile is fired via ini parameters.
- `bool CanUse(Player player, int playerID)` - Return `true` if the item can be used, `false` otherwise. Needed for things like boomerangs that have a limit to the amount that can be thrown.

**For weapons:**

- `void UseItemEffect(Player player, Rectangle rectangle)` - Used to create a visual effect, such as fire particles on a flame sword. Enchantment and Overhauled Enhancements define a third parameter, `void UseItemEffect(Player player, Rectangle rectangle, int lightLevel)`; the folder does not show whether tConfig passes that value (untested).
- `bool UseAmmo(Player P, bool CurrentState, Item Counter)` - return `true` to use ammo, `false` otherwise. You could make a weapon not use ammo 33% of the time, or not use ammo under certain conditions.
  - Called on both the ammo being used for shooting and the item that shoots it. The ammo method is called first, then the shooting item's method.
  - `P` is the shooting player.
  - `CurrentState` is the current status of using ammo (return it unchanged to leave it as-is).
  - If called from an item that shoots ammo, `Counter` is the ammo item. If called from an ammo item, `Counter` is the shooting item.
- `void HoldStyle(Player P)` - called every frame the item is held/selected, letting you override the vanilla hold-position logic entirely for your own custom holding animation (same pattern as the `holdStyle` ini attribute, see [List of Hold Styles](../lists/hold-styles.md), but implemented in code instead of picked by numeric ID). Confirmed in use by Avalon (`Ancient.cs`, `Quad Sunfury.cs`, `Shadow Mirror.cs`) - not previously documented anywhere on this wiki.
- `void UseStyle(Player P)` - called every frame the item is in use, letting you override the vanilla use-animation logic entirely for your own custom use animation (same pattern as the `useStyle` ini attribute, see [List of Use Styles](../lists/use-styles.md), but implemented in code instead of picked by numeric ID). Confirmed in use by Avalon (`Focus Beam 2.cs`, `Quad Sunfury.cs`, `Starlight Cannon.cs`) - not previously documented anywhere on this wiki.
- `void AffixName(ref string itemname, bool AfterPrefixing)` - Allows you to modify the item's display name, called twice: once before prefixing and once after.

**For equipable items:**

- `void Effects(Player player)` - Used to add passive effects that are active while the item is equipped.
- `bool CanEquip(Player P, int slot)` - return `true` to allow the player to equip the item, `false` otherwise.
- `void OnEquip(Player P, int slot)` - runs the moment you equip the item.
- `void OnUnequip(Player P, int slot)` - runs the moment you unequip the item.

**For accessories:**

- `bool AccCheck(Player player, int slot)` - allows overriding the "1 accessory of the same kind" rule. Return `true` to allow equipping the accessory in slot `slot` (3-7), `false` otherwise. Slots 3-7 are vanilla armor/accessory slots. Mods that add their own slots pass them as negative numbers (`-slot - 1`), as Accessory Slots+ does; see [Mod APIs](../mod-apis.md#slot-numbers-for-accessory-hooks). (Confirmed against Avalon's `Item\Item.cs`; a prior revision of this page had the parameter list as `Player P, slot i`, which is not valid C# - `slot` is not a type.)

**For armor:**

- `void SetBonus(Player player)` - Define effects that are only active while all armor pieces from a set are equipped.
- `void PlayerFrame(Player player)` - Define visual effects for set bonuses.
- `void VanityEffects(Player P)` - same as `Effects`, but only runs for items in your vanity slots.

**For weapons, armor/accessories, buffs, and ModPlayer:**

- `void DamageNPC(Player myPlayer, NPC npc, ref int damage, ref float knockback)` - Called when an NPC is hit with the weapon. You can add buff effects here, alter the damage and knockback, or spawn items.
- `void DealtNPC(Player myPlayer, NPC npc, double damage)` - Called after you damage an enemy; lets you see how much damage was dealt and perform some action.
- `void DealtPlayer(Player myPlayer, double damage, NPC npc)` - Called after the player takes damage from an NPC.
- `void DamagePVP(Player myPlayer, ref int damage, Player enemyPlayer)` - PvP method that lets you intercept damage taken and modify it. The Kase mod 3.9 uses a two-argument form on its item and projectile files, `void DamagePVP(ref int damage, Player enemyPlayer)` (untested which one tConfig calls).
- `void DealtPVP(Player myPlayer, int damage, Player enemyPlayer)` - PvP method that lets you react to the total damage dealt to the enemy player.
- `void OnSpawn(Player player)` - called when the player respawns. Most mods in the folder use this one-argument form. Two mods use a two-argument version, `OnSpawn(Player player, int id)`.
- `void FrameEffect(Player player)` - Similar to `PlayerFrame()`, but called for all items, buffs, etc. and doesn't care about set bonuses.
- `void PreDraw(Player P, SpriteBatch SP, ref bool LetDraw)` - Called before `DrawPlayer`; set `LetDraw` to `true` to let it continue with `DrawPlayer()`, `false` otherwise.
- `void PostDraw(Player player, SpriteBatch spriteBatch)` - called after `DrawPlayer`.
- `void RocketFrame(Player P, ref bool LetRocket, ref bool EmitDust)`
  - `LetRocket` (default `true`) can be set to `false` to remove all handling of rocket-boots velocity changes and dust effects.
  - `EmitDust` (default `true`) can be set to `false` to stop the player emitting dust when using any rocket boots.
- `void DirectionalMovement(Player P, ref bool LetRun, ref bool EmitDust, ref bool PlaySound)`
  - `LetRun` (default `true`) can be set to `false` to remove all handling of horizontal movement.
  - `EmitDust` (default `true`) can be set to `false` to remove dust emitted by things like Hermes Boots when moving fast.
  - `PlaySound` (default `true`) can be set to `false` to remove any stepping sound when running fast.
- `void CheckJump(Player P, ref bool LetJump, ref bool EmitDust, ref bool PlaySound)`
  - `LetJump` (default `true`) can be set to `false` to remove all handling of the jump key control.
  - `EmitDust` (default `true`) can be set to `false` to remove dust emitted by Cloud in a Bottle-like effects.
  - `PlaySound` (default `true`) can be set to `false` to remove the jump-related sound.
- `bool CanHitboxDamageNPC(Player P, Rectangle Hitbox, NPC N)` - called on NPCs that are in the player's weapon hitbox. Return `true` to hit the NPC, `false` otherwise (useful for melee weapons that hit through walls).
- `bool CanHitboxDamagePlayer(Player P, Rectangle Hitbox, Player P2)` - called on players in the player's weapon hitbox in PvP. Return `true` to hit the enemy player, `false` otherwise.

### Useful method calls or variables

- `Item Config.itemDefs.byName["Item Name"]` - get the custom Item object by name.
- `bool HasItem(int netID, int stack = -1)` - returns `true` if the player has the item; if `stack` is not `-1`, checks whether the player has at least that many. E.g. `somePlayer.HasItem(8, 3)` returns `true` if the player has at least 3 torches.
- `bool HasItem(string name, int stack = -1)` - same as above, but by name.

### Notes

The `MouseTip` class is used for adding tooltips to prefixes and in the `UpdateTooltip()` method. If `colored` is `true`, the tip appears green; if `colored` and `red` are both `true`, it appears red.

```csharp
public class MouseTip
{
    public string text;
    public bool colored;
    public bool red;
    public MouseTip(string text, bool colored = true, bool red = false)
    {
        this.text = text;
        this.colored = colored;
        this.red = red;
    }
}
```

### tConfig Custom Properties

| Name | Type | Description |
|---|---|---|
| displayName | string | Set the item's display name, which can be different from the .ini file name |
| pretendType | int | The ID value for an item you want it to act like. Affects items when they're on the ground or on the screen. |
| prefixType | int | The ID value for an item - gives your item the prefix capabilities of the specified item. |
| useSound | string | The name of a custom sound effect. |
| drawHair | int | Set to 1 to make it draw hair on top of the head texture; set to 2 to draw hair underneath. |
| drawHairAlt | bool | Set to True to draw the alternate hair for the player's hairstyle. |
| createTileName | string | The name of a custom tile that the item will place when used. |
| hasHands | bool | For body armor, set to True if your sprite includes hands. |
| hasArms | bool | For body armor, set to True if your sprite includes arms. |
| texture | string | Make one ini use another's texture; the texture must be of the same group. |
| [Recipe] | | Section marker; you can also use `[Recipe2]`, `[Recipe3]`, and so on to define multiple recipes. |
| Amount | int | The amount of items crafted at once. |
| needWater | bool | Set to True to require standing near water when crafting. |
| needLava | bool | Set to True to require standing near lava when crafting. |
| Items | string | Material required, e.g. `"1 Torch,2 Steel Chain"` means you need one torch and 2 steel chains. |
| Tiles | string | Require standing near a specific tile when crafting, e.g. `"Anvil"` forces the player to craft near an anvil. |

## Prefix

See [Prefix Class](prefix-class.md) for the full list of methods used to build `Prefix` objects.

In the global code file (`Prefix.cs`):

```csharp
List<Prefix> DefinePrefixes()
```

### Useful method calls or variables

- `Prefix SetWeight(double weight)` - set the weight of a prefix; returns the prefix itself.

### Notes

- If a prefix isn't loaded, the item gets the "Mysterious" prefix, and should regain the original prefix if the prefix's mod is reloaded.

### tConfig Custom Properties

| Name | Type | Description |
|---|---|---|
| [Stats] | | Section marker. |
| name | string | Name is required; this is what gets added to the item name. |
| suffix | bool | Set to True to make the name appear after the item name. |
| weight | double | Chance to get the prefix. |
| [Requirements] | | Section marker. |
| melee | bool | Requirement of the prefix; set to true to apply to melee weapons. |
| ranged | bool | Requirement of the prefix; set to true to apply to ranged weapons. |
| magic | bool | Requirement of the prefix; set to true to apply to magic weapons. |
| accessory | bool | Requirement of the prefix; set to true to apply to accessories. |
| [Item] | | Section marker. |
| manaCost | float | Multiplier to mana cost, e.g. 0.7 decreases mana cost by 30%. |
| damage | float | Multiplier to weapon damage, e.g. 1.5 increases damage by 50%. |
| scale | float | Multiplier to weapon scale. |
| knockback | float | Multiplier to weapon knockback. |
| shootSpeed | float | Multiplier to gun velocity. |
| speed | float | Multiplier to weapon speed. |
| defense | int | Increase item defense. |
| crit | int | Add to weapon critical chance, e.g. 2 adds 2% critical chance to the item. |
| [Player] | | Section marker. |
| defense | int | Increase player defense. |
| crit | int | Increase player total critical chance. |
| mana | int | Increase player max mana. |
| damage | float | Increase player damage, e.g. 5.5 adds 5.5 damage to all weapons. |
| moveSpeed | float | Increase player move speed. |
| meleeSpeed | float | Increase player melee speed. |

## NPC

- `void Initialize()`
- `void FindFrame(int currentFrame)` - Handle custom animations here.
- `void AI()` - Handle AI.
- `bool PreAI()` - Called before `AI()`; return `false` if you don't want the normal AI routine to run.
- `void PostAI()` - called after `AI()`.
- `bool SpawnNPC(int x, int y, int playerID)` - return `true` if you want the NPC to spawn.
- `void SetupShop(Chest chest)` - Handle shop items for your Town NPC.
- `string Chat()` - Return the line of text you want the NPC to say.
- `bool TownSpawn()` - return `true` if you want the NPC to spawn as a Town NPC.
- `void NPCLoot()` - Handle death events and drop items.
- `string SetName()` - Required method to set the name of your Town NPC.
- `void DealtNPC(double damage, Player player)` - Called after the NPC takes damage from a player or a player's projectile.
- `void DamagePlayer(Player player, ref int damage)`
- `void HitEffect(int hitDirection, double damage)` - Used primarily for visual (dust) effects and gore when the NPC is hit or killed.

### NPC Interface methods

- `string ChatFuncName()` - Return the text the player clicks on to call `ChatFunc()`.
- `void ChatFunc()` - Perform some action when the text is clicked. You can define an interface here, or even turn the NPC into Skeletron.
- `bool CanPlaceSlot(int slot, Item mouseItem)` - return `true` to let the player place/pick up an item in the specified slot. `mouseItem` is the item currently held by the mouse.
- `void PlaceSlot(int slot)` - Perform some action after an item has been placed or taken from the specified slot.
- `bool DropSlot(int slot)` - Called when the interface is closed. Return `true` if you want the item in the slot to be dropped, `false` otherwise.

### Drawing and chat overrides

- `bool PreDraw(SpriteBatch spriteBatch)` - Called before the default drawing code. Return `true` to execute the regular drawing code, `false` otherwise.
- `void PostDraw(SpriteBatch spriteBatch)` - Called after the default drawing code.
- `string DominantChat()` - return a non-empty string to override the `Chat` method. Added for things like temporary event texts.
- `string ShopOverFuncName()` - return a non-empty string to change the name of the left option on chat.
- `string KindChatFuncName()` - return a non-empty string to change the name of the right option button on chat.
- `bool ShopOverFun()` - return `true` to override setup shop, `false` otherwise.
- `bool KindChatFunc()` - return `true` to let the normal chat function be called.
- `void UpdateShop(Chest chest, int itemInShop)` - *undocumented*.

In the global code file (`NPC.cs`):

- `void UpdateNPC()` - called before each NPC update.

### Useful method calls or variables

- `Config.mainInstance.DrawNPCReal(int npcindex, bool behindtiles)` - call the drawing code for an individual NPC.
- `NPC Config.npcDefs.byName["NPC Name"]` - get the custom NPC object by name.
- `int npc.HasBuff(string buffname)` - returns the buff index of the requested buff, or `-1` if not found.
- `bool NPC.AnyNPCs(string name)` - returns `true` if any NPC of that name exists in the world, `false` otherwise.
- `npc.target` is a player index, or `255` when no player is targeted (`npc.TargetClosest(...)` sets it). Players are `0` to `254`, so `255` is not a real player; reading `Main.player[npc.target]` at 255 gives an inactive slot, and it may throw if the array is shorter (not checked here). Guard with `npc.target < 255` and `Main.player[npc.target].active` before using it. About 56 mods in the collection index `Main.player[npc.target]`, and only 12 of them check for 255 first.

### tConfig Custom Properties

| Name | Type | Description |
|---|---|---|
| animationType | int | The ID value of the NPC whose animation code you would like to use. |
| frameCount | int | The number of frames in your image. |
| soundHitName | string | The name of a custom sound effect. |
| soundKilledName | string | The name of a custom sound effect. |
| baseGravity | float | Affects the NPC's movement on the Y axis. |
| maxGravity | float | Affects the NPC's movement on the Y axis. |
| dontRelocate | bool | NPC won't automatically search for a house - you will need to manually select one for it. |
| dontDrawFace | bool | NPC's face won't show up in the NPC list and you won't see its death message. |
| dontDisplayLifeText | bool | Set to true to disable the NPC's hover info when you aim your mouse at it. |
| texture | string | Make one ini use another's texture; the texture must be of the same group. |

## Buff

There are separate methods for buffs on NPCs and buffs on the player.

**Signatures vary between mods.** Most buffs use the one-argument form, such as `Effects(Player player)` and `NPCEffects(NPC npc)`, as in the [Custom Buff tutorial](../../tutorials/custom-buff.md). The lines below show the four-argument form, which a few mods use. `NPCEffectsEnd` is one argument in four mods and two in three. Check the mod you're reading before copying a signature.

### Called every tick

- `void Effects(Player P, int buffIndex, int buffType, int buffTime)`
- `void NPCEffects(NPC N, int buffIndex, int buffType, int buffTime)`

### Called when the buff starts

- `void EffectsStart(Player P, int buffIndex, int buffType, int buffTime)`
- `void NPCEffectsStart(NPC N, int buffIndex, int buffType, int buffTime)`

### Called when the buff ends

- `void EffectsEnd(Player P, int buffIndex, int buffType, int buffTime)`
- `void NPCEffectsEnd(NPC N, int buffIndex, int buffType, int buffTime)`

### Used for saving/loading data

- `void Save(BinaryWriter writer)`
- `void Load(BinaryReader reader, int version)`

### Other

- `void DamageNPC(Player myPlayer, NPC npc, ref int damage, ref float knockback)` - Called when an NPC is hit with the weapon.
- `void DamagePlayer(Player player, ref int damage, NPC npc)` - Use to modify damage the player receives when hit by an NPC.
- `void DealtPlayer(Player player, double damage, NPC npc)` - Called after the player takes damage from an NPC.
- `void DamagePVP(Player myPlayer, ref int damage, Player enemyPlayer)`
- `void DealtPVP(Player myPlayer, int damage, Player enemyPlayer)`

## Projectile

- `void Initialize()`
- `void PreKill()` - Called before the projectile is removed. Mods in the folder define it with no parameters (39 definitions across seven mods); the five-argument `PreKill` above is the player's, not the projectile's.
- `void PostKill()` - Called after the projectile is removed. Mods in the folder define it with no parameters (25 definitions across seven mods).
- `void AI()`
- `bool PreAI()` - called before `AI()`; return `true` to execute `AI()`, `false` otherwise.
- `void PostAI()` - called after `AI()`.
- `void DamageNPC(NPC npc, ref int damage, ref float knockback)`
- `void DealtNPC(NPC npc, double damage, Player player)`
- `void DamagePlayer(ref int damage, Player player)` - apply code to a player hit by this projectile.
- `void DealtPlayer(double damage, Player player)` - apply code to a player hit by this projectile.
- `void Kill()` - Decide what to do when the projectile is destroyed. You could create an explosion, for instance.
- `bool tileCollide(Vector2 CollideVel)` - allows executing code when the projectile hits a tile (only for tile-colliding projectiles). Return `true` to run the normal collision code, `false` otherwise.
- `void DamagePVP(ref int damage, Player enemyPlayer)`
- `void DealtPVP(double damage, Player enemyPlayer)`
- `bool PreDraw(SpriteBatch spriteBatch)` - Called before the default drawing code. Return `true` to execute the regular drawing code, `false` otherwise.
- `void PostDraw(SpriteBatch spriteBatch)` - Called after the default drawing code.

### Useful method calls or variables

- `Projectile Config.projDefs.byName["Projectile Name"]` - get the custom Projectile object by name.
- `Color Projectile.GetColor(Color current)` - returns a color of the same brightness as `current`.
- `static void Projectile.ExplodeTile(int x, int y, int projtype, bool ExplodeWalls=false)` - use this in your projectiles to explode tiles like vanilla explosives do.

### tConfig Custom Properties

| Name | Type | Description |
|---|---|---|
| displayName | string | Set the projectile's display name, which can be different from the .ini file name. |
| aiPretendType | int | The Type to mimic. This would be the projectile's `Type` value. |
| killPretendType | int | *undocumented* |
| pretendType | int | *undocumented* |
| pretendName | string | Maps to `pretendType`, for default projectiles only. |
| hurtsTiles | bool | Set to false to make the projectile not cut tiles like grass/vines when passing through them, true otherwise. |
| color | float,float,float,float | Set the color, e.g. `"255,0,0,64"` means red=255, green=0, blue=0, alpha=64. |

## Tile

See [Tile Class](tile-class.md) for the properties and methods of the underlying `Tile` object, and [Tile Library](tile-library.md) for a community index of custom tiles that have been made.

- `void Initialize(int x, int y)` - Called when the tile is placed, or when the world is loaded.
- `void UseTile(Player player, int x, int y)` - Called when the player clicks on the tile.
- `void PlaceTile(int x, int y)` - Called when a tile is placed.
- `void KillTile(int x, int y, Player player)` - Called when a tile is destroyed. Jewelcrafting Mod, Jensen's Moon Mod and Poro's MWNN Mod instead define `void DestroyTile(int x, int y)` on some tiles, and the wiki doesn't list that name. Whether tConfig calls it is untested.
- `void PreKillTile(ref int x, ref int y, ref bool LetContinue, ref bool fail, ref bool effectOnly, ref bool noItem, Player P)` - called on your tile before it executes any logic; you can change its X, Y, and so on, allowing high-level manipulation of its death. Not recommended for general use.
- `bool StopKillTile(int x, int y)` - stop a tile from dying after it has dropped its particle effects, called after the `effectOnly`/`noItem` checks. Return `true` to stop `KillTile` there.
- `bool CanDestroyTile(int x, int y)` - Return `true` if the tile can be destroyed, `false` otherwise. Useful for a chest you want to be indestructible while it contains items.
- `bool CanDestroyAround(int x, int y, string Dir)` - called right after `CanDestroyTile`. Called 4 times in total, with `Dir` being `"Top"`, `"Bottom"`, `"Left"`, or `"Right"`, when tiles that surround your tile are about to break. Return `false` to stop them being destroyed, `true` if they can be destroyed.
- `void PostKillTile(int x, int y, string StoppedAt, Player P)` - the string argument tells you where the `KillTile` method ended when the tile died. Possible `StoppedAt` values:
  - `"Success"` - if the entire method ran.
  - `"StopKill"` - if `StopKillTile` returned `true`.
  - `"Unempty Chest"` - if you destroy a vanilla chest that has things in it.
  - `"Fail"` - if `KillTile`'s `fail` parameter was `true` and it got there.
  - `"EffectOnly"` - if `KillTile`'s `effectOnly` parameter was `true` and it got there.
  - `"CanDestroyAround"` - one of the `CanDestroyAround` methods returned `false`.
  - `"CanDestroyTile"` - `CanDestroyTile` returned `false`.
  - `"Immune Top"` - if you try destroying a tile that is under an indestructible vanilla tile.
  - `"PreKillTile"` - if `PreKillTile` changed `LetContinue` to `false`.
- `void Save(BinaryWriter writer)` - Called when the world is saved.
- `void Load(BinaryReader reader, int version)` - Called when the world is loaded.
- `static void SaveGlobal(BinaryWriter writer)` - Like `Save()`, but for static variables.
- `static void LoadGlobal(BinaryReader reader, int version)` - Like `Load()`, but for static variables.
- `void hitWire(int x, int y)` - called when a tile is activated by a wire.
- `void UpdateFrame(int x, int y)` - called when the tile's frame is updated. Several mods (Never Enough Devices, PASE TRAPS, Silpm Mod, ZZZZ Holo The Everything) use this coordinate form; no mod in the folder defines a zero-argument `UpdateFrame()`.
- `void Update()` - called every tick. Takes no coordinates, so save the coordinates in `Initialize()` if you need them. Most mods use this form (Minecarts, Awesome Christmas, The Kase mod 3.9, YYY Holotiles Static Set).
- `void Update(int x, int y)` - a coordinate form also found in the folder (Never Enough Devices, PASE TRAPS, Silpm Mod, ZZZZ WireStuff/Holo, YYY Holotiles Burst Diode). Use this if you need the tile's position each tick; both forms appear in working mods, so the exact rule for which one tConfig calls is not documented (untested).
- `void AddLight(int x, int y, ref float r, ref float g, ref float b)` - changes the light a tile emits. See [Working with Wire](../../tutorials/working-with-wire.md) for an example.
- `bool CheckTile(int x, int y)` - Overrides the normal `CheckTile` method. Check the consistency of tile types and frames. Return `true` if the check passes, `false` otherwise. **Note:** as of tConfig 23.1, this currently works backwards - `false` passes, `true` fails and destroys the tile.
- `bool CheckPlaceTile(int x, int y)` - Overrides the normal `CheckPlaceTile` method. Checks the ground, ceiling, surrounding area, etc. to see if the tile can be placed. Return `true` if the check passes, `false` otherwise.
- `bool CanExplode(int x, int y, int projectileType)` - Return `true` if the tile can be destroyed by an explosion, `false` otherwise. Only affects explosions from vanilla explosive projectiles, such as Bomb, Dynamite, Sticky Bomb, etc.
- `void MouseOverTile(int x, int y, Player P)` - can be used to make a tile give an item icon on the player's mouse cursor (such as custom beds showing they're clickable).

In the global code file (`Tile.cs`):

- `void ModifyWorld()` - Called after world generation; you can modify the world any way you want - put items in chests, modify tiles to add new ores, etc.

### Useful method calls or variables

- `int Config.tileDefs.ID["Tile Name"]` - get the custom tile's type ID by name.

### tConfig Custom Properties

| Name | Type | Description |
|---|---|---|
| PretendType | int | The Type to mimic. Set it to the ID of an existing tile to get similar behavior. |
| DropName | string | The name of the item to drop when the tile is destroyed. |
| furniture | string | Set to `'chair'`, `'table'`, `'torch'`, or `'door'` to meet NPC housing requirements. |
| pick/axe/hammer | float | Specifies resistance to pickaxes/axes/hammers. It's a multiplier, so the lower it is, the longer it takes to break the tile. |
| minPick/minAxe/minHammer | int | Specifies the minimum value required by the pickaxe/axe/hammer to break the tile. |
| Width | int | Specify the width of the tile. 1 by default. |
| Height | int | Specify the height of the tile. 1 by default. |
| mechToggle | string | The name of a tile to 'toggle' to when this tile is activated by wiring. |
| special | bool | If the tile is 1x1, use this to enable custom code being called. |
| hitSound | int | Specify the ID number for the sound to play when the tile is hit with a tool. |
| hitSoundName | string | Specify the name of the custom sound effect to play when the tile is hit with a tool. |
| hitSoundList | int | Specify the ID for the sound list to use. |
| directional | bool | Set to True to create 'multi-directional' tiles; the sprite frame changes based on the direction the player is facing when placing the tile. Frames must run horizontally - see the vanilla bed and door sprites for an example. |
| doorType | string | Set this to `"open"` or `"closed"`. If open, the sprite must have two frames of a 2x3 door. If closed, it must have one frame of a 1x3 door. |
| doorToggle | string | Set this to the name of the other tile to 'toggle' to when opening or closing. For example, `Open Stone Door.ini` would have `doorToggle=Closed Stone Door`. You can ignore this attribute if you want more control by handling it through code. |
| placeFrame | int | Specify the frame number to use when placing a tile. Zero by default. |
| placeOn | string | Specify how the tile can be placed. Current options: `solid`, `solidTop`, `wall`, `ceiling`, `side`, `air`. You can combine these, separated by a space - e.g. `placeOn=solid solidTop` to let a tile be placed on top of both solid and solidTop tiles (e.g. tables). Default behavior is `"solid wall ceiling side"` for solid tiles; non-solid tiles default to just `"solid"`. |
| light | float,float,float | Specify custom lighting for the tile. See the [Tile Light Attribute](../attributes/light-attribute.md) page for more details. |
| treasure | bool | Set to True to make the tile shine when using the Spelunker Potion. |
| dustType | int | The dust type you want the tile to emit when struck. |
| texture | string | Make one ini use another's texture; the texture must be of the same group. |
| [Drops] | | Define only new drops for an NPC without modifying its stats, e.g. `5-10 Torch=100`, meaning 100% chance of dropping 5 to 10 Torches. |

## Recipe

```csharp
Recipe.AddSimpleRecipe(object output, object... args)
```

Example uses:

```csharp
Item output = new Item();
output.SetDefaults("Gold Chest");
output.stack = 3;
Recipe.AddSimpleRecipe(output, "3 Chest", "10 Gold Bar", "@Work Bench")

Recipe.AddSimpleRecipe("2 Mega Spelunker Potion", "5 Spelunker Potion", "@Bottle", "@Water")

Recipe.AddSimpleRecipe("Lava Bottle", "Bottle", "@Lava")
```

`output` can be:

- An instance of `Item`.
- A string in the format:
  - `"{item name}"` - outputs one `{item name}`.
  - `"{amount} {item name}"` - outputs `{amount}` of `{item name}`.

`args` can be:

- Instances of `Item` - recipe materials.
- Strings in the format:
  - `"{item name}"` - requires one `{item name}` as material.
  - `"{amount} {item name}"` - requires `{amount}` of `{item name}` as material.
  - `"@{tile name}"` - tile required nearby.
  - `"@Water"` - water required nearby.
  - `"@Lava"` - lava required nearby.
- Ints - tile IDs required nearby.

## Config fields used by mods

These fields on `Config` appear in the mod collection's C# but aren't in the class sections above.
Each is described from how it's used, so treat the descriptions as untested.

| Field | Used as | What the code does with it |
|---|---|---|
| `Config.buffDefs.ID["Name"]` | dictionary of buff name to ID | Looked up by name, as with `itemDefs` and `wallDefs`. Final Cheat Menu 2 and Finaller Cheat Menu also iterate it with `.ID.dict`. |
| `Config.wallDefs.ID["Name"]` | dictionary of wall name to ID | Looked up by name when setting `T.wall`. |
| `Config.recipeByName` | `Add("name", recipe)` | Registers a recipe under a name. Used by Poro's MWNN Mod and a Recipe addon (12 calls). |
| `Config.armorSets[itemName]` | lookup from item name to set | Used by Achievements and Shockah Achievements to check whether the three armour pieces are the same set. |
| `Config.syncedRand` | a `Random` object | Used by Awesome Christmas and Flashkirby's Mounts and Stuff for random values that need to match across clients and server (untested that it does). |
| `Config.customNPCAmt`, `Config.customItemsAmt`, `Config.customWallAmt` | `int` | How many custom NPCs, items and walls exist. Used to size arrays such as `Main.maxNPCTypes + Config.customNPCAmt`. |
| `Config.mods` | list of mod names | The index of a mod is its position here (see the `IndexOf` note in [Mod Anatomy](../../guides/mod-anatomy.md)). |
| `Config.TrackConsole(modName, message, ticks)` | method | Shows a message on the in-game console for the given number of ticks (Portal Gun uses 60, Xbox Controller uses 120). Inferred from the calls (untested). |
| `Config.PrintConsole(message)` | method | Prints a debug line; BaseMod uses it to log a path sync (inferred, untested). |

## See also

- [Main Class](main-class.md)
- [Tile Class](tile-class.md)
- [Prefix Class](prefix-class.md)
- [Collision Class](collision-class.md)
- [Tile Library](tile-library.md)
