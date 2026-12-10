# List of Projectiles

The complete list of vanilla projectile IDs and names. A projectile's ID is
the value used for its `type` attribute, and is the value an item's `shoot`
attribute should point to in order to spawn it (see
[Item Attributes](../attributes/item-attributes.md) and
[Projectile Attributes](../attributes/projectile-attributes.md)).

Entries marked `(Enemy Projectile)` are spawned by NPCs rather than items.
Some IDs appear more than once in the source data under slightly different
names (e.g. Ebonsand Ball, Pearlsand Ball) - these are preserved as
documented rather than merged, since it's unclear which is a duplicate and
which is a distinct, unused leftover projectile.

| ID | Name | Notes |
|---|---|---|
| 0 | Null |  |
| 1 | Wooden Arrow |  |
| 2 | Flaming Arrow |  |
| 3 | Shuriken |  |
| 4 | Unholy Arrow |  |
| 5 | Jester Arrow |  |
| 6 | Magic Boomerang |  |
| 7 | Vilethorn |  |
| 8 | Vilethorn (end) |  |
| 9 | Starfury Star |  |
| 10 | Purification Powder |  |
| 11 | Vile Powder |  |
| 12 | Fallen Star |  |
| 13 | Grappling Hook |  |
| 14 | Musket Ball |  |
| 15 | Flower of Fire |  |
| 16 | Magic Missile |  |
| 17 | Nothing / Dirt Rod's Moving Dirt | **Warning:** do not use with a very low `useTime`, as it will duplicate dirt. The dirt also has no gravity, so it should only be used inside a safely contained box. |
| 18 | Orb of Light |  |
| 19 | Flamarang |  |
| 20 | Space Gun Ammo |  |
| 21 | Bone |  |
| 22 | Aqua Scepter |  |
| 23 | Harpoon |  |
| 24 | Spikey Ball |  |
| 25 | Ball'O Hurt |  |
| 26 | Blue Moon |  |
| 27 | Water Bolt |  |
| 28 | Bomb |  |
| 29 | Dynamite |  |
| 30 | Grenade |  |
| 31 | Sand (Enemy Projectile) |  |
| 32 | Ivy Whip |  |
| 33 | Thorn Chakram |  |
| 34 | Flamelash |  |
| 35 | Sunfury |  |
| 36 | Meteor Shot |  |
| 37 | Sticky Bomb |  |
| 38 | Harpy Feather (Enemy Projectile) |  |
| 39 | Mud Block |  |
| 40 | Ash Block |  |
| 41 | Hellfire Arrow |  |
| 42 | Sand (Sandgun) |  |
| 43 | Tombstone |  |
| 44 | Demon Sicle (Enemy Projectile) |  |
| 45 | Demon Scythe |  |
| 46 | Dark Lance |  |
| 47 | Trident |  |
| 48 | Throwing Knife |  |
| 49 | Spear |  |
| 50 | Glowstick |  |
| 51 | Seed |  |
| 52 | Wooden Boomerang |  |
| 53 | Sticky Glowstick |  |
| 54 | Poisoned Knife |  |
| 55 | Hornet Stinger (Enemy Projectile) |  |
| 56 | Ebonsand Ball |  |
| 57 | Cobalt Chainsaw |  |
| 58 | Mythril Chainsaw |  |
| 59 | Cobalt Drill |  |
| 60 | Mythril Drill |  |
| 61 | Adamantite Chainsaw |  |
| 62 | Adamantite Drill |  |
| 63 | Dao of Pow |  |
| 64 | Mythril Halberd |  |
| 65 | Ebonsand Ball |  |
| 66 | Adamantite Glaive |  |
| 67 | Pearlsand Ball |  |
| 68 | Pearlsand Ball |  |
| 69 | Holy Water |  |
| 70 | Unholy Water |  |
| 71 | Gravel Ball |  |
| 72 | Blue Fairy |  |
| 73 | Blue Twin Hook |  |
| 74 | Red Twin Hook |  |
| 75 | Clown Bomb |  |
| 76 | Single Harp Note |  |
| 77 | Single Harp Note w/ Tail |  |
| 78 | Dual Harp Note |  |
| 79 | Rainbow Rod |  |
| 80 | Ice Block |  |
| 81 | Wooden Arrow |  |
| 82 | Flaming Arrow |  |
| 83 | Eye Laser |  |
| 84 | Pink Laser |  |
| 85 | Flames |  |
| 86 | Pink Fairy |  |
| 87 | Pink Fairy (actually the blue one) |  |
| 88 | Purple Laser |  |
| 89 | Crystal Bullet |  |
| 90 | Crystal Shard |  |
| 91 | Holy Arrow |  |
| 92 | Hallow Star |  |
| 93 | Magic Dagger |  |
| 94 | Crystal Storm |  |
| 95 | Cursed Flame (Spell) |  |
| 96 | Cursed Flame (Spasmatism's projectile) |  |
| 97 | Cobalt Naginata |  |
| 98 | Poison Dart |  |
| 99 | Boulder |  |
| 100 | Death Laser |  |
| 101 | Eye Fire |  |
| 102 | "Bomb" | According to the default .ini files and Terraria's .cs files, it's simply named `bomb`, and was possibly never finished/used. This may be the bomb from bomb statues (removed in a later version), or Skeletron Prime's Prime Cannon bomb projectile. |
| 103 | Cursed Arrow |  |
| 104 | Cursed Bullet |  |
| 105 | Gungnir |  |
| 106 | Light Disc |  |
| 107 | Hamdrax |  |
| 108 | Explosives |  |
| 109 | Snow Ball |  |
| 110 | Bullet (Snowman Gangsta) |  |
| 111 | Bunny (pet) |  |

## See also

- [Projectile Attributes](../attributes/projectile-attributes.md)
- [List of Projectile AI Styles](projectile-ai-styles.md)
- [List of Items](items.md)
- [Item & Projectile Tutorial](../../tutorials/item-and-projectile-tutorial.md)
