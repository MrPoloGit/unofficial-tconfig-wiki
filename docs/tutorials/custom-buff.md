# How to Make a Custom Buff

## Requirements

Have tConfig properly installed.

It is recommended that another tutorial about creating custom objects be completed first, such as [How to Make a Custom Weapon](custom-weapon.md) or [How to Make an Accessory](accessory.md).

## Making a Custom Buff

### Setting up a ModPack

First, if not done already, create a ModPack folder inside your Terraria data folder (`C:\Users\Username\Documents\My Games\Terraria\ModPacks` by default).

Create a folder called "Buff" inside your ModPack folder.

### Buff .ini Creation

1. Go to your "Buff" folder.
2. Create a new .ini file, and name it whatever you want your buff to be called. In this tutorial we will use the name "Frozen". This means our .ini file will be named "Frozen.ini".
3. Open it, and write the following code in:

```ini
[Stats]
id=-1
tip='I can't move!'
debuff=True
```

- The `id=-1` line means your buff is a custom buff. This causes tConfig to look for custom code and an image when loading your buff into the game.
- The `tip='I can't move!'` line is what shows up when you move your mouse over the buff on your status bar.
- The `debuff=True` line tells the game that this is a debuff. The difference between a buff and a debuff is that a debuff can't be removed by right-clicking on it. Some debuffs are "Silenced" or "On Fire!", while some examples of buffs are "Ironskin" or "Shine".

### Buff .png Creation

Add a .png file called Frozen.png, with the image of what you want it to look like. This is the icon that will show up when your player is under the effects of your custom buff. A size around 32x32 should be good.

Remember, debuffs usually have a red background and can't be removed by right-clicking them. Buffs are usually on a blue background and CAN be dispelled by right-clicking them.

### Buff .cs Creation

Make a new file called Frozen.cs, also in the "Buff" folder, and add the following code into it:

```csharp
public static void Effects(Player player) 
{
        player.controlUp    = false;
        player.controlDown  = false;
        player.controlLeft  = false;
        player.controlRight = false;
        player.controlJump  = false;
}
```

The method `Effects()` is called while your player is under the effects of your buff. Pretty much any kind of coding could be written here, like increasing the spawn rate of things around you, or randomly dropping money from the sky. This particular example has 5 nearly identical commands, `player.controlX = false;`, meaning nearly the same thing. They access the Player Class's `controlX` booleans (true/false) and set them to false, meaning the player won't be able to use up/down/left/right/jump while the buff is active.

The first line, `Effects(Player player)`, means the player who has the buff on them can be referenced using `player.somethingFromPlayerClass`. There are many other player properties you can modify from a buff's `Effects` method.

## More Examples

### Using the Player Class

The following code allows you to reflect damage, walk on hellstone and meteor, walk on water and lava, place tiles really far away, and allows rocket flying:

```csharp
public static void Effects(Player player) 
{
        player.thorns=true;
        player.fireWalk=true;
        player.waterWalk=true;
        player.blockRange = 20;
        player.canRocket=true;
}
```

### Ice Spell

The NPC Class page shows all of the things you can change with a buff. A good example of this is a freeze spell:

```csharp
public static void NPCEffects(NPC npc)
{
    npc.velocity.X = npc.velocity.X /2f;
    npc.velocity.Y = npc.velocity.Y /2f;
    Color color = new Color(0, 144, 255, 100);
    npc.color = color;
}
public static void NPCEffectsEnd(NPC npc, int buffType)
{
    npc.color = default(Color);
}
```

`NPCEffects` is called whenever an NPC (town NPCs, enemies, bosses, etc.) is under the effects of the buff.

- `npc.velocity.X/Y = value` sets the NPC's velocity to a float value.
- `npc.color = color` sets the NPC's color attribute to the given color.

`NPCEffectsEnd` is called when the buff ends on an NPC.

- `npc.color = default(Color)` resets the NPC's color to its default.

## Activating Buffs

To activate a buff/debuff on yourself, under the appropriate effects section of a .cs file, add:

```csharp
myPlayer.AddBuff("your buff name", 300, false); //set the 300 to buff time
```

Note: to add buffs from the original game, use the type number of the buff you want to use instead of the name:

```csharp
myPlayer.AddBuff(28, 10800, false); //Werewolf
```

## See also

- [How to Make a Custom Weapon](custom-weapon.md)
- [How to Make an Item Use Scripting](item-use-scripting.md)
- [How to Make an Accessory](accessory.md)
- [Buff Attributes](../reference/attributes/buff-attributes.md)
- [List of Buffs](../reference/lists/buffs.md)
