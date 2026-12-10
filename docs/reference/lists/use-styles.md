# List of Use Styles

A use style controls the animation played when an item is used, set via an
item's `useStyle` attribute (see
[Item Attributes](../attributes/item-attributes.md)). useStyles have no
.ini files of their own and are currently hardcoded into the game.

| Style | Effect | Used For |
|---|---|---|
| 1 | General Swinging/Throwing | Used for ~80% of every usable item, including Swords, Acorns, Timers, etc. |
| 2 | Eating/Using | Used for all potions and healing items. |
| 3 | Stabbing | Used for Shortswords. |
| 4 | Holding Up | Used for Life Crystals, Mana Crystals, Summoning Items. |
| 5 | Holding Out | Used for Guns, Spellbooks, Drills, Chainsaws, Flails, Spears. |

Mods needing a custom use animation beyond these hardcoded styles can define
a `void UseStyle(Player P)` hook in the item's `.cs` file instead, which is
called every frame the item is in use and lets you override the animation
entirely in code. See the Item hooks in
[tConfig Classes & Hooks Overview](../classes/tconfig-classes.md).

## See also

- [Item Attributes](../attributes/item-attributes.md)
- [List of Hold Styles](hold-styles.md)
- [How to Make a Custom Weapon](../../tutorials/custom-weapon.md)
