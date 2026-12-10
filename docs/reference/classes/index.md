# Classes Reference

Reference documentation for the core C# classes and hooks that tConfig exposes to modders - method tables, property tables, and the full list of callbacks you can define.

- [tConfig Classes & Hooks Overview](tconfig-classes.md) - the key starting point for "what hooks can I use?": a full list of every moddable hook and callback across ModWorld, ModPlayer, Item, Prefix, NPC, Buff, Projectile, Tile, and Recipe.
- [Main Class](main-class.md) - the core coordinating class of the game, including its (largely internal/undocumented) static properties and methods.
- [Tile Class](tile-class.md) - the per-tile data structure (`Main.tile[x, y]`), its properties and methods.
- [Prefix Class](prefix-class.md) - the vanilla prefix definitions rewritten for tConfig, plus the builder methods used to define custom prefixes.
- [Collision Class](collision-class.md) - static collision-detection helpers, useful for writing custom NPC AI.
- [Tile Library](tile-library.md) - a community index of custom tiles already made, to help avoid duplicating effort.
