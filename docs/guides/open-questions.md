# Open Questions About tConfig

Things the wiki and the mod code do not settle yet. Each one changes how a mod should be judged, so each is listed with what would answer it.

## Framework behaviour

1. **Does tConfig run `Effects`, `UpdatePlayer`, `AI` and `Kill` for every player or projectile on every client?**
   Many mods assume it does, and some code paths only make sense if it does not. Until this is confirmed, code that is only safe when run on one client is a risk, not a proven bug. Answer: the framework source, or a test with two clients.

2. **Do NPCs run their `AI` on clients, or only on the server?**
   This decides whether AI code that spawns projectiles or changes shared state causes desync. Answer: a two-client test.

3. **Does `OverrideItemGrab` run for remote players?**
   This decides whether a pickup override works in multiplayer. Answer: the framework source or a test.

4. **Are the return values of `NPC.NewNPC`, `Projectile.NewProjectile` and `Item.NewItem` ever sentinel values?**
   Code that uses the return value without checking it can index past the array. Answer: the framework source.

## `.ini` loading

5. **Are attribute names case-sensitive?**
   Mods use several spellings of the same key (for example `knockback`, `knockBack`, `NoSunlight`, `NoSunLight`). If matching is case-sensitive, some of these are silently ignored. Answer: the loader source or a test.

6. **What happens when the same key appears twice in one section?**
   Several mods repeat a key with different values. If the last value wins, the first is dead. If the loader adds keys to a dictionary, the item or NPC may fail to load. Answer: the loader source.

7. **Are inline `;` comments stripped from values?**
   Some mods put comments after values (`aiStyle=19 ;note`). If they are not stripped, these values do not parse. Answer: the loader source or a test.

8. **Which recipe layout does the loader accept?**
   The [custom armor set tutorial](../tutorials/custom-armor-set.md) uses an `[Items]` section with `Name=count` lines and keeps `Amount` and `needWater` inside `[Recipe]`. The [item attribute reference](../reference/attributes/item-attributes.md) shows `Items=1 Name,2 Other` inside `[Recipe]`. Some mods use other forms, such as a `[Amount]` section with a `value=` key, or `[Recipe1]`. Answer: the loader source or a test.

## Build behaviour

9. **Does the ModPack Builder define `DEBUG` in release builds?**
   Code inside `#if DEBUG` is only compiled when the symbol is defined. Answer: a build log from the ModPack Builder.

10. **Does the ModPack Builder compile nested folders and backup folders?**
    Folders such as `Backup`, `BK`, `2` or `sket` may or may not be compiled, and a compile error inside one of them could break a whole mod. Answer: a build log from the ModPack Builder.

## Not yet checked

- Sprite and sound files (`.png`, `.wav`) are not reviewed.
- Mods that are not in the review folder are not covered.
