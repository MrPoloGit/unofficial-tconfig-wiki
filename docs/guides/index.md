# Guides

General-purpose guides that don't fit a single step-by-step tutorial - background knowledge, troubleshooting, and techniques that apply across many kinds of mods.

- [How to Be Self-Sufficient (Finding Information Yourself)](finding-information.md) - how to find item/NPC/projectile type IDs and dig through the decompiled game code and default `.ini` files yourself.
- [Error Compendium](error-compendium.md) - the most common ModPack Builder compile errors, explained and fixed.
- [Common Mod Pitfalls](common-mod-pitfalls.md) - runtime mistakes that compile fine but break in play (random-number traps, shared static state, drawing code doing game logic, and more), each taken from a real mod.
- [Using Codable.RunMethod, RunGlobalMethod & More](codable-runmethod.md) - how to call methods across mods and classes using Codable's `RunMethod`/`RunGlobalMethod`, and how `#INCLUDE` works.
- [Mod Implementation Strategies](mod-implementation-strategies.md) - how each mod in the folder is built, compared side by side.
- [Open Questions About tConfig](open-questions.md) - framework and loader behaviour the wiki has not settled yet, and what would settle each one.
- [How a tConfig Mod Is Put Together](mod-anatomy.md) - the folder layout, which file becomes which class, `Settings.json`, `Gore` textures, and the conventions mods use to share data.
