# Randomization

This page describes a randomization concept/feature area for tConfig: systems for randomizing item stats and (eventually) other content, along with ideas and planned work that were being tracked for it.

## Current Features

- Randomizes numeric attributes of items placed in chests during world generation.
- You can customize which attributes it randomizes, by how much, and what prefixes/suffixes it uses.
- An optional setting randomizes all crafted items - so when you craft a sword or anything else, you don't know exactly what you're going to get.
- An algorithm generates numbers such that higher numbers are more rare. This is used when randomizing items.
- Ability to increase the "luck" for each attribute, and the base luck for all randomization. The higher the luck, the higher the chances of getting a rare value.

## Stuff to Do

- Make it possible to craft items using randomized items. The newly crafted item should inherit stats from the required items. This is related to the Dynamic Recipes concept.
- More item randomization features, such as randomly applying buff effects, and randomly applying `.cs` files.
  - Idea: a folder called "Generic Code" (or similar) containing miscellaneous code files that could be randomly selected from, possibly broken down into categories.
- NPCs - randomly generating new versions of existing NPCs by changing their attributes and recoloring their sprite automatically. This would likely require generating a modpack that needs to be loaded.

## Ideas

With the system of adjustable item attributes, it becomes possible to increase or decrease an item's attributes at will. This leads to a few possibilities:

- **Weapon/tool degradation** - weapons, pickaxes, etc. could degrade through usage, in the sense that their attributes decrease over time (e.g. your sword starts doing less damage the more you use it).
- **Combining/upgrading items** - weapons and other items could be upgraded by combining them with other items. This could work through an NPC or a chest where you place items, click a button, and the items combine appropriately. New rare ores could increase damage or swing speed, or rare enemy drops could be used instead - giving players freedom to craft the weapon of their desire, while keeping the rarity of the required items as a reason to explore and find good chest loot.
- **Random shops** - shops placed randomly in the world, like chests, populated with random items every time the world loads.

## See also

- [Angles](angles.md)
- [Biome Spawning Methods](biome-spawning-methods.md)
- [Item Attributes](../attributes/item-attributes.md)
- [Prefix Class](../classes/prefix-class.md)
