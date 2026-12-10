# Main Class

The `Main` class is responsible for coordinating all the other classes and making sure they play nicely together. Since this class is the core of the game, changing any of its values could produce profound changes, including causing a game crash. That's not to say you shouldn't use this class - you should just be mindful of how your changes will affect things. Currently, only the static properties and methods are accessible, since `Main` doesn't have an object instance.

## Properties

| Name | Type | Description |
|---|---|---|
| chestDepositHover | bool | *undocumented* |
| chestDepositScale | float | *undocumented* |
| chestLootHover | bool | *undocumented* |
| chestLootScale | float | *undocumented* |
| chestStackHover | bool | *undocumented* |
| chestStackScale | float | *undocumented* |
| curMusic | int | *undocumented* |
| newMusic | int | *undocumented* |
| shop | Chest[] | *undocumented* |
| toggleFullscreen | bool | *undocumented* |

## Static Properties

| Name | Type | Description |
|---|---|---|
| antLionTexture | Texture2D | *undocumented* |
| armorAlpha | float | *undocumented* |
| armorArmTexture | Texture2D[] | *undocumented* |
| armorArmTextureCount | int | *undocumented* |
| armorArmTextureMax | int | *undocumented* |
| armorBodyTexture | Texture2D[] | *undocumented* |
| armorBodyTextureCount | int | *undocumented* |
| armorBodyTextureMax | int | *undocumented* |
| armorHeadTexture | Texture2D[] | *undocumented* |
| armorHeadTextureCount | int | *undocumented* |
| armorHeadTextureMax | int | *undocumented* |
| armorHide | bool | *undocumented* |
| armorLegTexture | Texture2D[] | *undocumented* |
| armorLegTextureCount | int | *undocumented* |
| armorLegTextureMax | int | *undocumented* |
| autoGen | bool | *undocumented* |
| autoJoin | bool | *undocumented* |
| autoPass | bool | *undocumented* |
| autoPause | bool | *undocumented* |
| autoSave | bool | *undocumented* |
| autoShutdown | bool | *undocumented* |
| availableRecipe | int[] | *undocumented* |
| availableRecipeY | float[] | *undocumented* |
| background | int | *undocumented* |
| backgroundHeight | int[] | *undocumented* |
| backgroundTexture | Texture2D[] | *undocumented* |
| backgroundWidth | int[] | *undocumented* |
| blackTileTexture | Texture2D | *undocumented* |
| bloodMoon | bool | *undocumented* |
| boneArmTexture | Texture2D | *undocumented* |
| bottomWorld | float | *undocumented* |
| bubbleTexture | Texture2D | *undocumented* |
| buffAlpha | float[] | *undocumented* |
| buffName | string[] | *undocumented* |
| buffString | string | *undocumented* |
| buffTexture | Texture2D[] | *undocumented* |
| buffTextureCount | int | *undocumented* |
| buffTextureMax | int | *undocumented* |
| buffTip | string[] | *undocumented* |
| caveParrallax | float | *undocumented* |
| cBuff | string | Keychar for Quick Buff |
| cDown | string | Keychar for Down |
| cdTexture | Texture2D | *undocumented* |
| chain2Texture | Texture2D | *undocumented* |
| chain3Texture | Texture2D | *undocumented* |
| chain4Texture | Texture2D | *undocumented* |
| chain5Texture | Texture2D | *undocumented* |
| chain6Texture | Texture2D | *undocumented* |
| chainTexture | Texture2D | *undocumented* |
| chat2Texture | Texture2D | *undocumented* |
| chatBackTexture | Texture2D | *undocumented* |
| chatLength | int | *undocumented* |
| chatLine | ChatLine[] | *undocumented* |
| chatMode | bool | *undocumented* |
| chatRelease | bool | *undocumented* |
| chatText | string | *undocumented* |
| chatTexture | Texture2D | *undocumented* |
| cHeal | string | Keychar for Quick Heal |
| checkForSpawns | int | *undocumented* |
| chest | Chest[] | *undocumented* |
| chestText | string | *undocumented* |
| cHook | string | Keychar for Grappling Hook |
| cInv | string | Keychar for Inventory |
| cJump | string | Keychar for Jump |
| cLeft | string | Keychar for Move Left |
| clientPlayer | Player | *undocumented* |
| cloud | Cloud[] | *undocumented* |
| cloudLimit | int | *undocumented* |
| cloudTexture | Texture2D[] | *undocumented* |
| cMana | string | Keychar for Quick Mana |
| combatText | CombatText[] | *undocumented* |
| craftGuide | bool | *undocumented* |
| craftingAlpha | float | *undocumented* |
| craftingHide | bool | *undocumented* |
| cRight | string | Keychar for Move Right |
| cThrowItem | string | Keychar for Throw Item |
| cUp | string | Keychar for Up |
| curRelease | int | *undocumented* |
| cursorAlpha | float | *undocumented* |
| cursorColor | Color | *undocumented* |
| cursorColorDirection | int | *undocumented* |
| cursorScale | float | *undocumented* |
| cursorTexture | Texture2D | *undocumented* |
| dayTime | bool | Returns true if it's daytime, false if it's nighttime. (Terraria v1.1.2) |
| debuff | bool[] | *undocumented* |
| dedServ | bool | *undocumented* |
| defaultIP | string | *undocumented* |
| drawTime | int | *undocumented* |
| dungeonTiles | int | *undocumented* |
| dungeonX | int | *undocumented* |
| dungeonY | int | *undocumented* |
| dust | Dust[] | *undocumented* |
| dustTexture | Texture2D | *undocumented* |
| editSign | bool | *undocumented* |
| engine | AudioEngine | *undocumented* |
| evilTiles | int | *undocumented* |
| fadeCounter | int | *undocumented* |
| fadeTexture | Texture2D | *undocumented* |
| femalePantsTexture | Texture2D | *undocumented* |
| femaleShirtTexture | Texture2D | *undocumented* |
| femaleShirt2Texture | Texture2D | *undocumented* |
| femaleShoesTexture | Texture2D | *undocumented* |
| femaleUnderShirtTexture | Texture2D | *undocumented* |
| femaleUnderShirt2Texture | Texture2D | *undocumented* |
| fixedTiming | bool | *undocumented* |
| focusRecipe | int | *undocumented* |
| fontCombatText | SpriteFont[] | *undocumented* |
| fontDeathText | SpriteFont | *undocumented* |
| fontItemStack | SpriteFont | *undocumented* |
| fontMouseText | SpriteFont | *undocumented* |
| frameRate | int | *undocumented* |
| frameRelease | bool | *undocumented* |
| gameMenu | bool | *undocumented* |
| gamePaused | bool | *undocumented* |
| getIP | string | *undocumented* |
| getPort | string | *undocumented* |
| ghostTexture | Texture2D | *undocumented* |
| gore | Gore[] | *undocumented* |
| goreTexture | Texture2D[] | *undocumented* |
| goreTextureCount | int | *undocumented* |
| goreTextureMax | int | *undocumented* |
| grabSky | bool | *undocumented* |
| guideItem | Item | *undocumented* |
| hardMode | bool | *undocumented* |
| hasArms | HashSet<int> | *undocumented* |
| hasFocus | bool | *undocumented* |
| hasHands | HashSet<int> | *undocumented* |
| HBLockTexture | Texture2D[] | *undocumented* |
| hcColor | Color | *undocumented* |
| heartTexture | Texture2D | *undocumented* |
| helpText | int | *undocumented* |
| hideUI | bool | *undocumented* |
| hotbarScale | float[] | *undocumented* |
| ignoreErrors | bool | *undocumented* |
| inputTextEnter | bool | *undocumented* |
| invAlpha | float | *undocumented* |
| invasionDelay | int | *undocumented* |
| invasionSize | int | *undocumented* |
| invasionType | int | *undocumented* |
| invasionWarn | int | *undocumented* |
| invasionX | double | *undocumented* |
| invDir | float | *undocumented* |
| inventoryBack10Texture | Texture2D | *undocumented* |
| inventoryBack2Texture | Texture2D | *undocumented* |
| inventoryBack3Texture | Texture2D | *undocumented* |
| inventoryBack4Texture | Texture2D | *undocumented* |
| inventoryBack5Texture | Texture2D | *undocumented* |
| inventoryBack6Texture | Texture2D | *undocumented* |
| inventoryBack7Texture | Texture2D | *undocumented* |
| inventoryBack8Texture | Texture2D | *undocumented* |
| inventoryBack9Texture | Texture2D | *undocumented* |
| inventoryBackTexture | Texture2D | *undocumented* |
| iS | float | *undocumented* |
| item | Item[] | *undocumented* |
| itemText | ItemText[] | *undocumented* |
| itemTexture | Texture2D[] | *undocumented* |
| itemTextureCount | int | *undocumented* |
| itemTextureMax | int | *undocumented* |
| jungleTiles | int | *undocumented* |
| keyState | KeyboardState | *undocumented* |
| lastItemUpdate | int | *undocumented* |
| lastNPCUpdate | int | *undocumented* |
| leftWorld | float | *undocumented* |
| libPath | string | *undocumented* |
| liquid | Liquid[] | *undocumented* |
| liquidBuffer | LiquidBuffer[] | *undocumented* |
| liquidTexture | Texture2D[] | *undocumented* |
| loadPlayer | Player[] | *undocumented* |
| loadPlayerPath | string[] | *undocumented* |
| loadWorld | string[] | *undocumented* |
| loadWorldPath | string[] | *undocumented* |
| logoTexture | Texture2D | *undocumented* |
| magmaBGFrame | int | *undocumented* |
| magmaBGFrameCounter | int | *undocumented* |
| manaTexture | Texture2D | *undocumented* |
| maxItemTypes | int | *undocumented* |
| maxItemUpdates | int | *undocumented* |
| maxMP | int | *undocumented* |
| maxNetPlayers | int | *undocumented* |
| maxNPCUpdates | int | *undocumented* |
| maxScreenH | int | *undocumented* |
| maxScreenW | int | *undocumented* |
| maxSectionsX | int | *undocumented* |
| maxSectionsY | int | *undocumented* |
| maxTilesX | int | *undocumented* |
| maxTilesY | int | *undocumented* |
| mcColor | Color | *undocumented* |
| menuFocus | int | *undocumented* |
| menuMode | int | *undocumented* |
| menuMultiplayer | bool | *undocumented* |
| menuServer | bool | *undocumented* |
| meteorTiles | int | *undocumented* |
| minScreenH | int | *undocumented* |
| minScreenW | int | *undocumented* |
| modVersion | string | *undocumented* |
| moonModY | short | *undocumented* |
| moonPhase | int | *undocumented* |
| moonTexture | Texture2D | *undocumented* |
| motd | string | Message of the day |
| mouseColor | Color | *undocumented* |
| mouseHC | bool | *undocumented* |
| mouseItem | Item | *undocumented* |
| mouseLeftRelease | bool | *undocumented* |
| mouseRightRelease | bool | *undocumented* |
| mouseState | MouseState | Gives information about the position and state of the mouse and its buttons. |
| mouseTextColor | byte | *undocumented* |
| mouseTextColorChange | int | *undocumented* |
| music | Cue[] | *undocumented* |
| musicFade | float[] | *undocumented* |
| musicVolume | float | *undocumented* |
| myPlayer | int | *undocumented* |
| netMode | int | Very useful property for making multiplayer-friendly mods. 1 = client computer, 2 = server. Use in conjunction with `NetMessage` to handle server-side behavior. |
| netPlayCounter | int | *undocumented* |
| NewText | String/int | Displays text on screen. Used as `Main.NewText("This is the text", 175, 75, 255)`. The three numbers refer to red, green, and blue respectively for the chat color. |
| newWorldName | string | *undocumented* |
| ninjaTexture | Texture2D | *undocumented* |
| npc | NPC[] | An array of all the NPCs in the world. (Further testing needed: it appears the length is fixed at 201 with not all NPCs initialized. It also appears the `whoAmI` values of NPCs refer to their position in this array.) |
| npcChatFocus1 | bool | *undocumented* |
| npcChatFocus2 | bool | *undocumented* |
| npcChatFocus3 | bool | *undocumented* |
| npcChatRelease | bool | *undocumented* |
| npcChatText | string | *undocumented* |
| npcFrameCount | int[] | *undocumented* |
| npcShop | int | *undocumented* |
| npcTexture | Texture2D[] | *undocumented* |
| npcTextureCount | int | *undocumented* |
| npcTextureMax | int | *undocumented* |
| numAvailableRecipes | int | *undocumented* |
| numChatLines | int | *undocumented* |
| numClouds | int | The number of clouds |
| numDust | int | *undocumented* |
| numStars | int | *undocumented* |
| oldMouseState | MouseState | *undocumented* |
| oldStatusText | string | *undocumented* |
| player | Player[] | *undocumented* |
| playerBeltTexture | Texture2D | *undocumented* |
| playerEyesTexture | Texture2D | *undocumented* |
| playerEyeWhitesTexture | Texture2D | *undocumented* |
| playerHairTexture | Texture2D[] | *undocumented* |
| playerHairTextureCount | int | *undocumented* |
| playerHairTextureMax | int | *undocumented* |
| playerHands2Texture | Texture2D | *undocumented* |
| playerHandsTexture | Texture2D | *undocumented* |
| playerHeadTexture | Texture2D | *undocumented* |
| playerInventory | bool | *undocumented* |
| playerPantsTexture | Texture2D | *undocumented* |
| PlayerPath | string | *undocumented* |
| playerPathName | string | *undocumented* |
| playerShirtTexture | Texture2D | *undocumented* |
| playerShoesTexture | Texture2D | *undocumented* |
| playerUnderShirt2Texture | Texture2D | *undocumented* |
| playerUnderShirtTexture | Texture2D | *undocumented* |
| projectile | Projectile[] | *undocumented* |
| projectileTexture | Texture2D[] | *undocumented* |
| projectileTextureCount | int | *undocumented* |
| projectileTextureMax | int | *undocumented* |
| rand | Random | *undocumented* |
| raTexture | Texture2D | *undocumented* |
| recentIP | string[] | *undocumented* |
| recentPort | int[] | *undocumented* |
| recentWorld | string[] | *undocumented* |
| recipe | Recipe[] | *undocumented* |
| releaseUI | bool | *undocumented* |
| resetClouds | bool | *undocumented* |
| reTexture | Texture2D | *undocumented* |
| rightWorld | float | *undocumented* |
| rockLayer | double | *undocumented* |
| SavePath | string | *undocumented* |
| saveTimer | int | *undocumented* |
| screenHeight | int | *undocumented* |
| screenLastPosition | Vector2 | *undocumented* |
| screenPosition | Vector2 | *undocumented* |
| screenWidth | int | *undocumented* |
| serverStarting | bool | *undocumented* |
| showFrameRate | bool | *undocumented* |
| showItemOwner | bool | *undocumented* |
| showItemText | bool | *undocumented* |
| showSpam | bool | *undocumented* |
| showSplash | bool | *undocumented* |
| shroomCapTexture | Texture2D | *undocumented* |
| sign | Sign[] | *undocumented* |
| signBubble | bool | *undocumented* |
| signText | string | *undocumented* |
| signX | int | *undocumented* |
| signY | int | *undocumented* |
| skipMenu | bool | *undocumented* |
| soundBank | ??? | *undocumented* |
| soundChat | SoundEffect | *undocumented* |
| soundCoins | SoundEffect | *undocumented* |
| soundDig | SoundEffect[] | *undocumented* |
| soundDoorClosed | SoundEffect | *undocumented* |
| soundDoorOpen | SoundEffect | *undocumented* |
| soundDoubleJump | SoundEffect | *undocumented* |
| soundDrown | SoundEffect | *undocumented* |
| soundFemaleHit | SoundEffect[] | *undocumented* |
| soundGrab | SoundEffect | *undocumented* |
| soundGrass | SoundEffect | *undocumented* |
| soundInstanceChat | SoundEffectInstance | *undocumented* |
| soundInstanceCoins | SoundEffectInstance | *undocumented* |
| soundInstanceDig | SoundEffectInstance[] | *undocumented* |
| soundInstanceDoorClosed | SoundEffectInstance | *undocumented* |
| soundInstanceDoorOpen | SoundEffectInstance | *undocumented* |
| soundInstanceDoubleJump | SoundEffectInstance | *undocumented* |
| soundInstanceDrown | SoundEffectInstance | *undocumented* |
| soundInstanceFemaleHit | SoundEffectInstance[] | *undocumented* |
| soundInstanceGrab | SoundEffectInstance | *undocumented* |
| soundInstanceGrass | SoundEffectInstance | *undocumented* |
| soundInstanceItem | SoundEffectInstance[] | *undocumented* |
| soundInstanceMaxMana | SoundEffectInstance | *undocumented* |
| soundInstanceMenuClose | SoundEffectInstance | *undocumented* |
| soundInstanceMenuOpen | SoundEffectInstance | *undocumented* |
| soundInstanceMenuTick | SoundEffectInstance | *undocumented* |
| soundInstanceNPCHit | SoundEffectInstance[] | *undocumented* |
| soundInstanceNPCKilled | SoundEffectInstance[] | *undocumented* |
| soundInstancePlayerHit | SoundEffectInstance[] | *undocumented* |
| soundInstancePlayerKilled | SoundEffectInstance | *undocumented* |
| soundInstanceRoar | SoundEffectInstance[] | *undocumented* |
| soundInstanceRun | SoundEffectInstance | *undocumented* |
| soundInstanceShatter | SoundEffectInstance | *undocumented* |
| soundInstanceSplash | SoundEffectInstance[] | *undocumented* |
| soundInstanceTink | SoundEffectInstance[] | *undocumented* |
| soundInstanceUnlock | SoundEffectInstance | *undocumented* |
| soundInstanceZombie | SoundEffectInstance[] | *undocumented* |
| soundItem | SoundEffect[] | *undocumented* |
| soundMaxMana | SoundEffect | *undocumented* |
| soundMenuClose | SoundEffect | *undocumented* |
| soundMenuOpen | SoundEffect | *undocumented* |
| soundMenuTick | SoundEffect | *undocumented* |
| soundNPCHit | SoundEffect[] | *undocumented* |
| soundNPCKilled | SoundEffect[] | *undocumented* |
| soundPlayerHit | SoundEffect[] | *undocumented* |
| soundPlayerKilled | SoundEffect | *undocumented* |
| soundRoar | SoundEffect[] | *undocumented* |
| soundRun | SoundEffect | *undocumented* |
| soundShatter | SoundEffect | *undocumented* |
| soundSplash | SoundEffect[] | *undocumented* |
| soundTink | SoundEffect[] | *undocumented* |
| soundUnlock | SoundEffect | *undocumented* |
| soundVolume | float | *undocumented* |
| soundZombie | SoundEffect[] | *undocumented* |
| spamCount | int | *undocumented* |
| spawnTileX | int | *undocumented* |
| spawnTileY | int | *undocumented* |
| spikeBaseTexture | Texture2D | *undocumented* |
| splashTexture | Texture2D | *undocumented* |
| stackCounter | int | *undocumented* |
| stackDelay | int | *undocumented* |
| stackSplit | int | *undocumented* |
| star | Star[] | *undocumented* |
| starTexture | Texture2D[] | *undocumented* |
| statusText | string | *undocumented* |
| stopTimeOuts | bool | *undocumented* |
| sun2Texture | Texture2D | *undocumented* |
| sunModY | short | *undocumented* |
| sunTexture | Texture2D | *undocumented* |
| tConfigHash | string | *undocumented* |
| teamColor | Color[] | *undocumented* |
| teamCooldown | int | *undocumented* |
| teamCooldownLen | int | *undocumented* |
| teamTexture | Texture2D | *undocumented* |
| textBackTexture | Texture2D | *undocumented* |
| tile | Tile[,] | *undocumented* |
| tileAlch | bool[] | *undocumented* |
| tileBlockLight | bool[] | *undocumented* |
| tileColor | Color | *undocumented* |
| tileCount | int[] | A map of the number of tiles (indexed by tile type) "near" the current player. Used for checking the player's current biome. |
| tileCut | bool[] | *undocumented* |
| tileDropName | string[] | *undocumented* |
| tileDungeon | bool[] | *undocumented* |
| tileFrameImportant | bool[] | *undocumented* |
| tileHeight | int[] | *undocumented* |
| tileLavaDeath | bool[] | *undocumented* |
| tileMergeDirt | bool[] | *undocumented* |
| tileName | string[] | *undocumented* |
| tileNoAttach | bool[] | *undocumented* |
| tileNoFail | bool[] | *undocumented* |
| tilePretendType | int[] | *undocumented* |
| tileShine | int[] | *undocumented* |
| tilesLoaded | bool | *undocumented* |
| tileSolid | bool[] | *undocumented* |
| tileSolidTop | bool[] | *undocumented* |
| tileStone | bool[] | *undocumented* |
| tileTable | bool[] | *undocumented* |
| tileTexture | Texture2D[] | *undocumented* |
| tileTextureCount | int | *undocumented* |
| tileTextureMax | int | *undocumented* |
| tileWaterDeath | bool[] | *undocumented* |
| tileWidth | int[] | *undocumented* |
| time | double | Used in conjunction with `Main.dayTime` to determine time of day. (Terraria v1.1.2) If `Main.dayTime == true`, `Main.time` goes from 0.0 (dawn) to 54000.0 (nightfall) and resets. If `Main.dayTime == false`, `Main.time` goes from 0.0 (nightfall) to 32400.0 (dawn) and resets; 16200.0 (midnight) is in the middle. |
| timeOut | int | *undocumented* |
| topWorld | float | *undocumented* |
| trashItem | Item | *undocumented* |
| trashTexture | Texture2D | *undocumented* |
| treeBranchTexture | Texture2D[] | *undocumented* |
| treeTopTexture | Texture2D[] | *undocumented* |
| updateTime | int | *undocumented* |
| verboseNetplay | bool | *undocumented* |
| versionNumber | string | *undocumented* |
| versionNumber2 | string | *undocumented* |
| wallHouse | bool[] | *undocumented* |
| wallTexture | Texture2D[] | *undocumented* |
| wallTextureCount | int | *undocumented* |
| wallTextureMax | int | *undocumented* |
| waveBank | WaveBank | *undocumented* |
| windSpeed | float | *undocumented* |
| windSpeedSpeed | float | *undocumented* |
| worldID | int | *undocumented* |
| worldName | string | *undocumented* |
| WorldPath | string | *undocumented* |
| worldPathName | string | *undocumented* |
| worldSurface | double | *undocumented* |

## Methods

Main has no documented non-static methods.

## Static Methods

### armorSwap()

```csharp
public static Item armorSwap(Item newItem)
```

Swaps the equipped item on right click (uncertain). Returns the previous `Item`, unconfirmed.

### BankCoins()

```csharp
public static void BankCoins()
```

*undocumented.* Returns no value.

### CalculateDamage()

```csharp
public static double CalculateDamage(int Damage, int Defense)
```

Calculates the damage that would be dealt for a given damage/defense pair. Returns the final damage as a `double`.

### ChestCoins()

```csharp
public static void ChestCoins()
```

*undocumented.* Returns no value.

### CursorColor()

```csharp
public static void CursorColor()
```

*undocumented.* Returns no value.

### DamageVar()

```csharp
public static int DamageVar(float dmg)
```

*undocumented.* Returns an `int`, purpose unconfirmed.

### FindWindow()

```csharp
public static IntPtr FindWindow(string lpClassName, string lpWindowName)
```

A wrapper around the native WinAPI `FindWindow` function. This function finds a window with caption `lpWindowName` and window class name `lpClassName` (see the [Windows FindWindow documentation](http://msdn.microsoft.com/en-us/library/windows/desktop/ms632596(v=vs.85).aspx) for details). Returns a handle to the window that has the specified class name and window name.

### GetInputText()

```csharp
public string GetInputText(string oldString)
```

*undocumented.* Returns a `string`, purpose unconfirmed.

### GetKeyState()

```csharp
public static short GetKeyState(int keyCode)
```

*undocumented.* Returns a `short`, purpose unconfirmed.

### LoadLibrary()

```csharp
public static IntPtr LoadLibrary(string dllToLoad)
```

Loads a DLL library (uncertain). Returns an `IntPtr`, unconfirmed.

## Notes

This page lists engine internals exposed by tConfig for modding purposes. Many of them have no recorded description in the source wiki - these are intentionally kept as `*undocumented*` rather than removed, since the property or method names themselves are often useful starting points (e.g. for texture or sound-effect lookups) even without a description.

## See also

- [tConfig Classes & Hooks Overview](tconfig-classes.md)
- [Tile Class](tile-class.md)
- [Collision Class](collision-class.md)
- [Prefix Class](prefix-class.md)
