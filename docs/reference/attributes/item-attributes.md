# Item Attributes

These are the attributes recognized on tConfig items, set either in the item's `.ini` file or via item-scripting code.

Recipe keys (`Amount`, `needWater`, `needLava`, `Items`, `Tiles`) go in a `[Recipe]` section, or `[Recipe2]`, `[Recipe3]` and so on for more recipes. They're listed with the other custom properties in the [Classes & Hooks reference](../classes/tconfig-classes.md#item) rather than in the tables below. Some mods write `knockback` in lowercase; the spelling used on this page and in most mods is `knockBack`.

**Recipe layout is not settled.** The [custom armor set tutorial](../../tutorials/custom-armor-set.md) puts the ingredients in an `[Items]` section as `Name=count` lines, with `Amount` and `needWater` as keys inside `[Recipe]`. This page instead shows `Items=1 Name,2 Other` as a single key inside `[Recipe]`. Both are used in mods, and the loader's accepted form has not been confirmed. Mods that use other layouts (for example a `[Amount]` section with a `value=` key) are listed in the review notes, not documented here.

**Inheriting from another item (`parent`).** Paradise Lost sets `parent=_Parent Spell Token` (and similar) in 56 item files, and the parent `.ini` sits in the same `Item` folder under that name. Those parent files are templates, marked with `;; Inherit data` comments. This wiki's sources don't document how tConfig resolves `parent`, so treat this as the pattern mods use, not a guaranteed rule.

## Terraria Attributes

| Name | Type | Description |
|---|---|---|
| width | int | The width of the item's hitbox while in use. This is used for collision detection to see if a tile or NPC is being hit by it. This is multiplied by `scale` to get the final size. There are 16 pixels per tile, so a size of 8 to 20 is ideal. |
| height | int | As above, but for the height of the hitbox. |
| name | string | The name of the item shown in-game. (Default: `"Unnamed"`) |
| crit | int | The amount of critical hit percentage that this item adds. An amount of 10 would add 10%, for example. When used as armor or an accessory, it will always be applied. When it's on a weapon, it will only apply to attacks with that weapon. The base percentage for all players is 4% for each attack. |
| mech | bool | Whether this item shows wires when held. Sadly, it does not apply to accessories, since the game checks if the held item has the `mech` attribute set to true, as opposed to any equipped items as well. |
| reuseDelay | int | The time in frames before this item may be used again. There are 60 frames in one second. |
| melee | bool | Whether the damage this item deals is considered melee. Affected by appropriate modifiers. Melee takes priority over ranged, and ranged takes priority over magic. |
| magic | bool | Whether the damage this item deals is considered magic. Affected by appropriate modifiers. Melee takes priority over ranged, and ranged takes priority over magic. |
| ranged | bool | Whether the damage this item deals is considered ranged. Affected by appropriate modifiers. Melee takes priority over ranged, and ranged takes priority over magic. |
| placeStyle | int | For placed tiles, this is the subimage to use. For example, torches. |
| buffTime | int | When used, if the item has a valid `buffType` assigned to it, that buff will last this many frames. Remember that there are 60 frames in one second. |
| buffType | int | The type of buff to add to the player using the item, according to that buff's `type` attribute. This will last for a number of frames equal to `buffTime`. See the [List of Buffs](../lists/buffs.md) for more information, or the tutorial on [How to Make a Custom Buff](../../tutorials/custom-buff.md). |
| noWet | bool | Whether the item will be held while selected and in the water. For example, a Breathing Reed will be held, but a Torch will not. |
| vanity | bool | Whether or not the item is a vanity item. |
| mana | int | How much mana is consumed to use this item. If you do not have enough mana, you cannot use it. |
| channel | bool | Whether the item is channeled or not. This means that while the use button is held, the item will remain in constant effect. An example of this is the spell Magic Missile. |
| manaIncrease | int | How much the player's max mana increases by when the item is used. |
| noMelee | bool | Whether this item is allowed to deal damage with its sprite. Typically set to true for a ranged weapon, which would rely on its projectiles to deal damage instead. |
| noUseGraphic | bool | Whether this item's sprite is drawn while it is in use. Thrown weapons like Dynamite use this, because it is immediately tossed to the ground to create the illusion of being used. |
| lifeRegen | int | The higher this value, the quicker life is regenerated. |
| shootSpeed | float | If this item creates a valid projectile on use, this is the speed of the projectile that is created. It is the number of pixels it travels per second. There are 16 pixels per tile, and 60 frames per second. For reference, a Wooden Bow creates an arrow at a speed of 6.1. |
| alpha | int | The alpha blending value of the item's sprite. 255 is fully transparent (invisible) and 0 is fully opaque (solid). |
| ammo | int | If you set this attribute on an item, it is considered ammunition and can be consumed by another item that uses ammo. The item that uses this ammo needs to set its `useAmmo` attribute equal to this item's `ammo` attribute. See the [List of Ammo](../lists/ammo.md), the [List of Projectiles](../lists/projectiles.md), and the [Ammo Guide](../../tutorials/custom-ammo.md) tutorial for more information. |
| useAmmo | int | If this item requires ammo, specify the `ammo` attribute here. This only works for regular ammo already in the game - see the [List of Ammo](../lists/ammo.md). If you want to use custom ammo, see the [Ammo Guide](../../tutorials/custom-ammo.md) tutorial for details. |
| autoReuse | bool | Whether the item is used continuously while the use button is held down. Contrast with the `channel` attribute. |
| accessory | bool | Whether this item is equipped in the accessory slot. |
| axe | int | Used to determine how much power this item has as an axe. Tiles have an attribute called `minAxe` that checks this value, to see if the tile is affected by this item. |
| healMana | int | How much mana is restored when this item is used. |
| bodySlot | int | Which armor to draw on the body slot while worn. If set to -1, the item cannot be worn in that slot. Setting it to -2 will indicate a custom armor. Refer to [How to Make Custom Armor](../../tutorials/custom-armor.md) and List of Armor Types for more information. (Default: `-1`) |
| legSlot | int | Which armor to draw on the leg slot while worn. If set to -1, the item cannot be worn in that slot. Setting it to -2 will indicate custom boots. Refer to [How to Make Custom Armor](../../tutorials/custom-armor.md) and List of Armor Types for more information. (Default: `-1`) |
| headSlot | int | Which armor to draw on the head slot while worn. If set to -1, the item cannot be worn in that slot. Setting it to -2 will indicate a custom helmet. Refer to [How to Make Custom Armor](../../tutorials/custom-armor.md) and List of Armor Types for more information. (Default: `-1`) |
| potion | bool | This attribute's name is misleading, as this refers to healing effects. If set to true, you may not use any other items with this attribute until the cooldown elapses. This applies to healing items and mushrooms. |
| color | Color | The color to blend the sprite with. By default, it will just draw the sprite normally. Items made of base metal (copper, gold, iron) have a grey sprite and use this to colorize them. (Default: `default(Color)`) |
| consumable | bool | If this attribute is set to true, then one item from the stack is removed each time the item is used. |
| createTile | int | The type of tile to place in the world, equal to that tile's `type` attribute. It will be placed at the mouse cursor, and the game will check to ensure the tile is valid for placement, such as being adjacent to a wall or tile. For custom tiles, see the tConfig Attributes section of the [Tile Attributes](tile-attributes.md) page for more information. |
| createWall | int | The type of wall to place in the world, equal to that wall's `type` attribute. It will be placed at the mouse cursor, and the game will check to ensure the wall is valid for placement, such as being adjacent to another wall or tile. For custom walls, see the tConfig Attributes section of the [Wall Attributes](wall-attributes.md) page for more information. |
| damage | int | How much damage the item does to the target, if it hits. (Default: `-1`) |
| defense | int | How much defense this item provides while worn. Will only work while the item is in an accessory slot or worn as armor. Remember that every two points of defense will reduce incoming damage by 1! |
| hammer | int | Used to determine how much power this item has as a hammer. Tiles have an attribute called `minHammer` that checks this value, to see if the tile is affected by this item. |
| healLife | int | How much life is restored when this item is used. |
| holdStyle | int | The way that the character will hold the item while in use. See the [List of Hold Styles](../lists/hold-styles.md) for more information. |
| knockBack | float | How many pixels an enemy is knocked back when the item successfully damages them. Again, one tile is made of 16 pixels. Note that NPCs have an attribute called `knockBackResist` which, along with the NPC's `scale` attribute, act as multipliers to reduce or increase the `knockBack` amount. For example, compare Pinky with a King Slime. |
| maxStack | int | How many items can exist in one inventory slot before a new one is used. For example, ammo and building materials stack up to 250. (Default: `1`) |
| pick | int | Used to determine how much power this item has as a pick. Tiles have an attribute called `minPick` that checks this value, to see if the tile is affected by this item. |
| rare | int | The color to draw the item's name in, with rarer items having more exotic colors. This is strictly cosmetic. Items with a `rare` value greater than 0 are immune to lava, so common building materials will be destroyed, while powerful ones are retained. |
| scale | float | A multiplier that scales the sprite's drawing size. A value of 1.0 makes it the same size as the sprite would normally be, while 2.0 is twice the size and 0.5 is half the size. (Default: `1`) |
| shoot | int | The type of projectile to spawn when this item is used, based on that projectile's `type` attribute. See the [List of Projectiles](../lists/projectiles.md). If you want to spawn a custom projectile, see the [Item & Projectile Tutorial](../../tutorials/item-and-projectile-tutorial.md) for more information. |
| stack | int | How many items are in the current stack. Will not exceed `maxStack`. See above for more information. (Default: `1`) |
| toolTip | string | A line of text just below the item's name which appears when the mouse is hovering over it and the inventory is open. This usually lists things such as flavor text and the effects the item performs. You can specify up to 8 custom lines of text. Most mods write `toolTip` with a capital T, but some write `tooltip` in lowercase (Thorium Content Pack, Mystic Horizons, GodMode 3). Whether tConfig treats the two spellings the same is not confirmed (untested). |
| toolTip2 | string | See above. |
| toolTip3 | string | See above. |
| toolTip4 | string | See above. |
| toolTip5 | string | See above. |
| toolTip6 | string | See above. |
| toolTip7 | string | See above. |
| tileBoost | int | *undocumented* |
| type | int | Type refers to the unique identifier for a specific item type. If you set your custom item's type to 300, it would then act like a Battle Potion. For a full list of item types, see the [List of Items](../lists/items.md). For a custom item, if you set it to -1, the game will assign it a new, unique type value for your item. For more information, see the [tConfig Classes](../classes/tconfig-classes.md) page. (Default: `-1`) |
| useStyle | int | The animation that is played when the item is used. Use styles do not have any `.ini` files and are currently hardcoded into the game. See the [List of Use Styles](../lists/use-styles.md) for more information about the different styles available for use, or How to Create a Use Style for making your own! |
| useSound | int | The type of sound to play when the item is used. Sounds do not have any `.ini` files and are currently hardcoded into the game. See the [List of Sounds](../lists/sounds.md) for more information on the different sounds available for use. |
| useTime | int | How long it takes to use the item, in frames. While the item is in use, you cannot take other actions. There are 60 frames in one second. Thus, a `useTime` of 120 would lock your actions for two full seconds. (Default: `100`) |
| useAnimation | int | How long it takes the animation to play for the item, in frames. See above for more information. An interesting quirk is that if `useTime` is lower than `useAnimation`, it will be activated one or more times per use. (Default: `100`) |
| value | int | How much the item is worth, in copper coins, when you sell it to a merchant. It costs 1/5th of this to buy it back from them. An easy way to remember the value is platinum, gold, silver, copper, or PPGGSSCC. For example, an item worth 1 platinum, 50 gold, and 25 silver pieces: `value = 01502500`. |
| useTurn | bool | Whether the player will turn to face the direction the player is moving when the item is used. For example, a sword would make you face left or right, but a spear would not. Set this to false to prevent the player from switching directions while swinging a weapon. |
| beingGrabbed | bool | *undocumented* |
| active | bool | *undocumented* |
| bodyType | int[] | *undocumented* |
| buy | bool | *undocumented* |
| buyOnce | bool | *undocumented* |
| headType | int[] | *undocumented* |
| keepTime | int | *undocumented* |
| lavaWet | bool | *undocumented* |
| legType | int[] | *undocumented* |
| material | bool | *undocumented* |
| netID | int | *undocumented* |
| noGrabDelay | int | *undocumented* |
| owner | int | *undocumented* |
| ownIgnore | int | *undocumented* |
| ownTime | int | *undocumented* |
| position | Vector2 | *undocumented* |
| potionDelay | int | *undocumented* |
| prefix | byte | *undocumented* |
| release | int | *undocumented* |
| social | bool | *undocumented* |
| spawnTime | int | *undocumented* |
| velocity | Vector2 | *undocumented* |
| wet | bool | *undocumented* |
| wetCount | byte | *undocumented* |
| wornArmor | bool | *undocumented* |
| manaRegen | int | Increases the player's mana regeneration rate while the item is held or equipped. Confirmed in use on Avalon's "Awakened Rose Bodyarmor" and "The Wizard's Hat". |
| noGravity | bool | Set to true to make the item ignore gravity while on the ground (used by floating "soul"-like items, similarly to `Dust.noGravity`). Confirmed in use on Avalon's "Soul Essence" and "Soul of Blight"; see also the `pretendType`/`MovementType` floating-movement note on the [tConfig Classes](../classes/tconfig-classes.md) page. |

## tConfig Attributes

These are not listed in the original wiki's attribute table, but show up constantly across this wiki's own tutorials and in released mods (confirmed against Avalon v16.6). They are grouped here separately because, unlike the attributes above, they are tConfig-specific rather than inherited from vanilla Terraria.

| Name | Type | Description |
|---|---|---|
| className | string | Tells tConfig which base class (`Item`, `Projectile`, `NPC`, `Tile`, `Buff`, ...) the `.ini` file's companion `.cs` code should be compiled against. Usually just matches the containing folder (e.g. `className=Item` for a file in the `Item` folder), but see the [Ammo Guide](../../tutorials/custom-ammo.md) for a case where a `Projectile`-folder `.ini` needs it set explicitly. Harmless (and commonly left in place by copy-paste) even on items with no `.cs` file at all. |
| setName | string | Groups multiple armor pieces (helmet/body/legs) into the same named "set" for `SetBonus` purposes - pieces that share the same `setName` are treated as belonging to one set. Used throughout [How to Make Custom Armor](../../tutorials/custom-armor.md), but not previously mentioned on the [How to Make a New Armor Set](../../tutorials/custom-armor-set.md) page, which documents `SetBonus` itself without explaining how pieces are grouped. |
| projectile | string | String-by-name equivalent of `shoot`: the name of the custom (or vanilla) projectile this item fires, instead of its numeric `type`. Used throughout the [Item & Projectile Tutorial](../../tutorials/item-and-projectile-tutorial.md) and [How to Make a Custom Magic Weapon](../../tutorials/custom-magic-weapon.md). |
| createWallName | string | String-by-name equivalent of `createWall`: the name of the custom (or vanilla) wall this item places, instead of its numeric `type`. Used in the [Wall Tutorial](../../tutorials/wall-tutorial.md). |
| useSoundName | string | String-by-name equivalent of `useSound`: the name of a custom sound effect (without the `.wav` extension) to play when the item is used, instead of a numeric built-in sound ID. Use one or the other, not both - see [Custom Sounds](../../tutorials/custom-sounds.md). |
| buffName | string | String-by-name equivalent of `buffType`: the name of the custom (or vanilla) buff this item applies on use, instead of its numeric `type`. Confirmed in use throughout Avalon (e.g. "Attraction Potion", "Battlefront Potion", "Boost Potion"). |

## See also
- [List of Items](../lists/items.md)
- [Projectile Attributes](projectile-attributes.md)
- [How to Make a Basic Item](../../tutorials/basic-item.md)
- [How to Make Custom Armor](../../tutorials/custom-armor.md)
- [Ammo Guide: Creating Custom Ammo](../../tutorials/custom-ammo.md)
