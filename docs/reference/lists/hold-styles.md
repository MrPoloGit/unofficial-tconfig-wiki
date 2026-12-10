# List of Hold Styles

A hold style controls how the player character visually holds an item that
is in use, set via an item's `holdStyle` attribute (see
[Item Attributes](../attributes/item-attributes.md)).

## Terraria Hold Styles

| ID | Name | Description |
|---|---|---|
| 0 | Default | Used by most usable items. |
| 1 | Held Light Sources | Used by candles, torches, glowsticks, etc. |
| 2 | Breathing Reed | Used by the Breathing Reed. |

## tConfig Hold Styles

The source wiki page left the tConfig-specific hold styles table blank
(its placeholder text literally read "This will be filled out later"), so
no additional tConfig-specific hold styles are documented here.

In practice, mods needing a custom hold animation beyond the numeric IDs above
skip `holdStyle` entirely and instead define a `void HoldStyle(Player P)` hook
in the item's `.cs` file, which is called every frame the item is held and
lets you position it however you like in code. See the Item hooks in
[tConfig Classes & Hooks Overview](../classes/tconfig-classes.md).

## See also

- [Item Attributes](../attributes/item-attributes.md)
- [List of Use Styles](use-styles.md)
- [How to Make a Basic Item](../../tutorials/basic-item.md)
