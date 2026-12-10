# List of Ammo

The IDs below are the defaults used by an item's `ammo` attribute in a
tConfig .ini file. If a weapon sets `useAmmo` to one of these values, it
will accept any item whose own `ammo` attribute matches it - this is how a
single weapon (e.g. any bow) can fire any arrow-type item.

You can also define entirely custom ammo types using the `ammoName`
attribute instead of a numeric `ammo` ID - see
[Item Attributes](../attributes/item-attributes.md) and the
[Ammo Guide: Creating Custom Ammo](../../tutorials/custom-ammo.md) tutorial.

| ID | Ammo Group | Examples |
|---|---|---|
| 1 | Arrows | Wooden Arrow, Flaming Arrow, Unholy Arrow, Holy Arrow, Hellfire Arrow, Jester Arrow, Cursed Arrow |
| 14 | Bullets | Musket Ball, Silver Bullet, Meteor Shot, Crystal Bullet, Cursed Bullet |
| 15 | Fallen Star | *undocumented* |
| 23 | Gel | *undocumented* |
| 42 | Sand | Sand Block, Pearlsand Block, Ebonsand Block |
| 51 | Seed | *undocumented* |

## See also

- [Item Attributes](../attributes/item-attributes.md)
- [Ammo Guide: Creating Custom Ammo](../../tutorials/custom-ammo.md)
- [List of Items](items.md)
- [List of Projectiles](projectiles.md)
