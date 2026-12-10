# List of Projectile AI Styles

The complete list of vanilla projectile AI styles. A projectile's AI style
is set with its `aiStyle` attribute (see
[Projectile Attributes](../attributes/projectile-attributes.md)), and
determines which built-in movement/behavior the projectile uses.

| Style | Effect | Used For |
|---|---|---|
| 0 | Bullet style. Projectile isn't affected by gravity. | Bullets |
| 1 | Arrow style. Projectile is affected by gravity. | Arrows |
| 2 | Thrown style. | Bones, Knives, Shuriken |
| 3 | Boomerang. Projectile returns to the player. | Boomerangs, Thorn Chakram, Light Disc(s) |
| 4 | Progressive fading. | Vilethorn |
| 5 | Falling star effect. Projectile spins and is surrounded by sparkles. | Fallen Star, Starfury |
| 6 | Powder effect. | Purification Powder, Vile Powder |
| 7 | Grapple. Projectile attaches to surfaces. | Grappling Hook, Ivy Whip, Dual Hook |
| 8 | Magic bounce effect. Projectile bounces; bouncing is much ‘springier’ than effect #14 or #16. | Ball of Fire, Water Bolt |
| 9 | Controlled bolt. Follows the mouse cursor until released, then shoots off in the direction it last moved. | Magic Missile, Flamelash, Rainbow Rod |
| 10 | Falling block effect. Projectile acts like falling sand. | Sand Block, Silt Block |
| 11 | Follow effect. Projectile follows the player. | Orb of Light, Fairy (Fairy Bell) |
| 12 | Water stream effect. | Aqua Scepter |
| 13 | Harpoon effect. | Harpoon |
| 14 | Bounce effect. Projectile is thrown, then falls and bounces (except for Type 53). | Glowstick, Sticky Glowstick, Spiky Ball |
| 15 | Flail effect. | Ball o' Hurt, Blue Moon, Sunfury, Dao of Pow |
| 16 | Bounce/explode effect. Projectile is thrown, then falls and bounces (except Type 37). | Grenades, Dynamite, Bombs, Sticky Bomb |
| 17 | Stationary. | Tombstones |
| 18 | Exponential acceleration. Projectile accelerates over time, spins, and has dark sparkles. | Demon Scythe, Demon Sickle |
| 19 | Polearm effect. Projectile extends a small distance from the player. | Dark Lance, Spear, Trident, Cobalt Naginata, Mythril Halberd, Adamantite Glaive, Gungnir |
| 20 | Motorized tool positioning. | Chainsaws and Drills, Hamdrax |
| 21 | No-gravity effect. Projectile bounces off walls and emits a purple particle effect. | Notes |
| 22 | *undocumented* | Ice Block |
| 23 | Similar to the water stream effect (12), and drops dust. | Eye Fire, Flames |
| 24 | Shards. Projectile 'wiggles' in a set direction. | Crystal Shards, Crystal Storm |
| 25 | *undocumented* | Boulder |
| 26 | Bunny effect. | Pet Bunny |

## See also

- [Projectile Attributes](../attributes/projectile-attributes.md)
- [List of Projectiles](projectiles.md)
- [Item & Projectile Tutorial](../../tutorials/item-and-projectile-tutorial.md)
