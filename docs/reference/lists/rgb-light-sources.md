# List of RGB Values of Light Sources

The red/green/blue multiplier values used by vanilla light-emitting tiles,
in the same format as a tile's `Light` attribute (see
[Tile Light Attribute](../attributes/light-attribute.md)). A value of
`1f, 1f, 1f` emits the same white light as a Torch; values are effectively
multipliers of the light emitted by a Torch, so larger numbers emit
stronger/brighter light.

**Note:** this list is incomplete. According to the source wiki page, the
following light sources were never documented: Glowstick, Sticky Glowstick,
Mining Helmet, the Fairy buff, the Orb of Light buff, the Shine buff,
Demonite Ore, Moonglow, and Lava.

| Name | Red | Green | Blue | Additional Notes |
|---|---|---|---|---|
| Torch | 1f | 0.95f | 0.8f | None |
| Blue Torch | 0f | 0.1f | 1.3f | None |
| Red Torch | 1f | 0.1f | 0.1f | None |
| Green Torch | 0f | 1f | 0.1f | None |
| Purple Torch | 0.9f | 0f | 0.9f | None |
| White Torch | 1.3f | 1.3f | 1.3f | None |
| Yellow Torch | 0.9f | 0.9f | 0f | None |
| Demon Torch | - | - | - | Changes by code every frame |
| Cursed Torch | 0.85f | 1f | 0.7f | None |
| Demon Altar | 0.32f | 0.1f | 0.45f | Changes by code every frame |
| Shadow Orb | 0.32f | 0.1f | 0.45f | Changes by code every frame |
| Candle | 1f | 0.95f | 0.65f | None |
| Copper Chandelier | 1f | 0.95f | 0.8f | None |
| Silver Chandelier | 1f | 0.95f | 0.8f | None |
| Gold Chandelier | 1f | 0.95f | 0.65f | None |
| Meteorite | 0.56f | 0.43f | 0.15f | None |
| Chain Lantern | 0.65f | 0.8f | 0.54f | None |
| Water Candle | 0.3f | 0.3f | 0.75f | None |
| Jungle Spores | 0.42f | 0.81f | 0.52f | None |
| Mushroom Grass | 0.1f | 0.3f | 0.6f | Changes by code every frame |
| Glowing Mushrooms | 0.1f | 0.3f | 0.6f | Changes by code every frame |
| Giant Glowing Mushrooms | 0.1f | 0.3f | 0.6f | Changes by code every frame |
| Furnace | 0.75f | 0.45f | 0.25f | None |
| Hellforge | 0.75f | 0.45f | 0.25f | None |
| Adamantite Forge | 0.75f | 0.45f | 0.25f | None |
| Blinkroot | 0.1f | 0.4f | 0.6f | Only while the plant is growing |
| Fireblossom | 0.8f | 0.2f | 0.2f | None |
| Lamp Post | 1f | 1f | 1f | None |
| Tiki Torch | 1f | 0.97f | 0.85f | None |
| Chinese Lantern | 1f | 0.95f | 0.8f | None |
| Skull Lantern | 1f | 0.97f | 0.85f | None |
| Candelabra | 1f | 0.95f | 0.65f | None |
| Crystal Ball | 0f | 0.3f | 0.6f | Changes by code every frame |
| Disco Ball | - | - | - | Changes by code every frame |
| Blue Crystal Shard | 0f | 0.05f | 0.25f | Changes by code every frame |
| Pink Crystal Shard | 0.2f | 0f | 0.15f | Changes by code every frame |
| Purple Crystal Shard | 0.1f | 0f | 0.2f | Changes by code every frame |
| Blue Light | 0.1f | 0.2f | 0.5f | None |
| Red Light | 0.5f | 0.1f | 0.1f | None |
| Green Light | 0.2f | 0.5f | 0.1f | None |
| Demonite Brick | 0.12f | 0.07f | 0.32f | None |

## See also

- [Tile Light Attribute](../attributes/light-attribute.md)
- [Tile Attributes](../attributes/tile-attributes.md)
- [How to Make a Weapon That Emits Light](../../tutorials/lighting-weapon.md)
- [List of Tiles](tiles.md)
