# List of Dusts

Dust particles are small visual effects (sparks, blood, smoke, powder,
etc.) spawned by `Dust.NewDust` and similar calls, keyed by a numeric dust
type. This is a list of dust types, with their ID and a short description
of their appearance and known uses.

Entries marked `*` make different colored light depending on the particle
type. The entry marked `**` is also called the "Divide-by-Zero" particle,
for obvious reasons.

| ID | Appearance | Notes |
|---|---|---|
| 0 | Brown Particle | |
| 1 | Gray Particle | |
| 2 | Green Particle | |
| 3 | Green Leaves Particle | Blade of Grass? |
| 4 | Gray Particle | Slime, Hellbat, Toxic Sludge hit effect |
| 5 | Red Particle | Blood |
| 6 | Flame Particle* | Fiery Greatsword, Fireball, Imp hit effect, all Meteor particles, half of the Hellfire Arrow trail |
| 7 | Brown Particle | Wooden Chest Mimic hit effect |
| 8 | Dark Brown Particle | |
| 9 | Brown Particle | |
| 10 | Light Brown Particle | Gold Chest Mimic hit effect |
| 11 | Gray Particle | |
| 12 | Red Particle | |
| 13 | Light Blue Particle | |
| 14 | Dark Blue Particle | Corrupted Slime hit effect, Demonite? |
| 15 | White and Light Blue Particles* | Cursed Skull hit effect, half of the Holy Arrow trail, Magic Missile? |
| 16 | Light Blue Particle | Wyvern hit effect |
| 17 | Light Blue Particle | Clouds? |
| 18 | Yellow Particle | Hornet Stinger trail, Seeker, Vile Spit hit effect |
| 19 | Yellow Particle | |
| 20 | Purification Powder* | |
| 21 | Vile Powder* | |
| 22 | Dark Brown Particle | |
| 23 | Dark Red Particle | |
| 24 | Dark Gray Particle | |
| 25 | Red Particle | One of Meteor Head's hit effects |
| 26 | Bone Particle | Skeleton, Skeletron, Bone Serpent hit effect |
| 27 | Purple Particle* | Night's Edge, Dark Lance, Shadow Armor's Rocket Boots, Chaos Ball |
| 28 | Red Particle | |
| 29 | Water Particle* | Water Sphere, Muramasa? |
| 30 | Gray Particle | |
| 31 | Light Gray Particle | Hardmode bosses, Mummy hit effect, half of the Hellfire Arrow trail |
| 32 | Yellow Particle | |
| 33 | Light Blue Particle | Water |
| 34 | *undocumented* | No particle? |
| 35 | Faint Flame Light* | Lava? |
| 36 | Dark Gray Particle | |
| 37 | Dark Blue Particle | Shadow Chest Mimic hit effect, Demonite? |
| 38 | Dark Red Particle | |
| 39 | Green Particle | Jungle Armor particles |
| 40 | Small Green Particle | Man Eater hit effect |
| 41 | Water Particle* | |
| 42 | Small Blue Particle | |
| 43 | Very Small White Particle* | |
| 44 | Green Particle* | Jungle Spore |
| 45 | White Particle* | |
| 46 | Dark Green Particle | Poisoned |
| 47 | Dark Green Particle | |
| 48 | Dark Green Particle | |
| 49 | Dark Green Particle | |
| 50 | Red Particle | |
| 51 | Light Gray Particle | |
| 52 | Purple Particle | |
| 53 | Dark Green Particle | |
| 54 | Black Particle | Wraith, Possessed Armor hit effect |
| 55 | Fire Particle* | Flamethrower? |
| 56 | Water Particle* | |
| 57 | Yellow Particle* | Hallowed Weapons? |
| 58 | Purple Particle* | Half of the Holy Arrow trail |
| 59 | Blue Particle* | Blue Torch |
| 60 | Red Particle* | Red Torch |
| 61 | Green Particle* | Green Torch |
| 62 | Purple Particle* | Purple Torch |
| 63 | White Particle* | White Torch |
| 64 | Yellow Particle* | Yellow Torch |
| 65 | Demon Particle* | Demon Torch |
| 66 | White Particle** | |
| 67 | Light Blue Particle* | |
| 68 | Light Blue Particle* | Larger |
| 69 | Purple Particle | |
| 70 | Light Purple Particle* | |
| 71 | Light Purple Particle (more) | Chaos Enemies hit effect |
| 72 | Pink Particle | Gastropod hit effect |
| 73 | Pink Particle* | |
| 74 | Green Flame Particle* | Cursed Flames? |
| 75 | Green Flame Particle | Cursed Torch |
| 76 | White Particle | Snow |

You can also look up the "Dust" image in the game's textures folder to see
every particle type side by side.

## Debug weapon

A simple debug script for finding dust IDs in-game: apply it to any weapon
(preferably a very slow one, with the same `useAnimation` and `useTime`)
and it will show a different dust type with every swing, displaying its ID
above the player's head so you can pick the one you want.

```csharp
int effect = -1;

public void UseItem(Player player, int playerID)
{
    effect += 1;
    if (effect > 76) effect = 0;
    player.HealEffect(effect);
}

public void UseItemEffect(Player player, Rectangle rectangle)
{
    Color color = new Color();
    int dust = Dust.NewDust(new Vector2((float) rectangle.X, (float) rectangle.Y), rectangle.Width, rectangle.Height, effect, (player.velocity.X) + (player.direction * 3), player.velocity.Y, 100, color, 2.0f);
    Main.dust[dust].noGravity = true;
}
```

## Alternate viewing

The debug weapon above is useful, but it only shows one dust type at a
time, and many particle types have properties besides color that are hard
to judge from a single swing. An alternative is a makeshift mod tool that
creates a row of bowls spewing dusts with their ID numbers displayed above
them (two items were used to select a dust type, one of which skips
further ahead). The dust produced depends on screen position - higher
resolutions/widescreen will show more of them at once. Some dusts glow and
some don't; if one is too bright to tell apart from its neighbors, breaking
a bowl on either side and moving back and forth can help isolate it.
Particle 66 was excluded from that tool, since it will quickly cover the
whole screen. (The original page linked to a download for this tool, but
the link is no longer available.)

You can also try Romulan Paladin's Dust and Sound Catalog Mod to view and
browse different dusts and sounds in-game with more direct control.

## Adding a particle effect to a weapon

This assumes you already have a base weapon you want to add a dust effect
to. In your mod's Item folder, create a new text document named the same
as your weapon's class (e.g. `Darkfire.cs`), open it, and add:

```csharp
public static void UseItemEffect(Player player, Rectangle rectangle)
{
    Color color = new Color();
    // This is the same general effect used by the Fiery Greatsword
    int dust = Dust.NewDust(new Vector2((float) rectangle.X, (float) rectangle.Y), rectangle.Width, rectangle.Height, 6, (player.velocity.X * 0.2f) + (player.direction * 3), player.velocity.Y * 0.2f, 100, color, 1.9f);
    Main.dust[dust].noGravity = true;
}
```

Replace the dust ID (`6` above) with whatever particle effect you want from
the table at the top of this page.

## See also

- [List of Gore](gore.md)
- [How to Make a Custom Weapon](../../tutorials/custom-weapon.md)
- [Item Attributes](../attributes/item-attributes.md)
