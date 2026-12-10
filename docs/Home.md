# Unofficial tConfig Wiki

A cleaned-up, personal reorganization of the old tConfig modding wiki for
Terraria - the same information, minus the Fandom ads, broken tables, and
dead navigation boxes.

tConfig is a now-unofficial/legacy Terraria modding framework. This wiki
covers installing it, writing mods against it (items, NPCs, tiles, world
generation, and more), and looking up the attributes, hooks, and IDs it
exposes.

## Start here

- [Getting Started](getting-started/index.md) - install tConfig, set up a server, and keep mods up to date across versions.
- [Tutorials](tutorials/index.md) - step-by-step guides for making items, weapons, armor, tiles, NPCs, world generation, and more.
- [Guides](guides/index.md) - general-purpose background knowledge: finding information yourself, fixing common compile errors, cross-mod method calls.
- [Reference](reference/index.md) - attribute tables, class/hook documentation, and numeric ID lists to look things up while you work.

## Suggested path for a first mod

1. [Install Guide](getting-started/install-guide.md) to get tConfig running.
2. [How to Make a Basic Item](tutorials/basic-item.md) to make your first item and confirm your modpack builds.
3. Branch out from there into [Tutorials](tutorials/index.md) for the specific thing you want to add (a weapon, an NPC, a custom tile, world generation...), using [Reference](reference/index.md) to look up attributes and hooks as you go.
4. If the build fails, check the [Error Compendium](guides/error-compendium.md); if you're stuck on what ID or hook to use, see [How to Be Self-Sufficient](guides/finding-information.md).

## A note on scope

This wiki intentionally excludes documentation specific to the old
tConfig v1.0.6.1 class internals (`Chest`, `Cloud`, `Dust`, `Gore`, `Item`,
`Lighting`, `Liquid`, `Main`, `NPC`, `Player`, `Projectile`, `Recipe`,
`Sign`, `Star`, `WorldGen`, and `Collision` classes as they existed at that
specific old version) - those pages live only in the raw `ref/` source if
you ever need them.
