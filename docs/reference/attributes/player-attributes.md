# Player Attributes

Unlike the other attribute pages, these are not `.ini`-file attributes - they're fields and properties on the `Player` class that scripted code (item use scripts, buffs, custom AI, etc.) can read or modify directly in C#. Each line below shows the attribute being set and what the effect is, as a comment.

```csharp
player.statDefense += 10000000000000000000000000000000; //Defence increase/decrease
player.statLifeMax2 += 20; //increases the player's max life
player.velocity.X = 0.3f; //movespeed horizontal
player.velocity.Y = 0.3f; //movespeed vertical
player.immune = true; //immune against damage
player.AddBuff(22, 3000, false); //add a buff (buff ID, time)
player.moveSpeed += 0.2f; //movement speed
player.gravControl = true; //control over gravity
player.manaCost -= 0.20f; //cost of mana
player.fireWalk = true; //can walk on fire bricks
player.magicDamage += 0.15f; //overall magic damage
player.rangedCrit += 15; //overall ranged crit
player.magicCrit += 15; //overall magic crit
player.meleeCrit += 15; //overall melee crit
player.meleeDamage += 0.15f; //overall melee damage
player.rangedDamage += 0.15f; //overall ranged damage
player.spaceGun = true; //*lets you shoot spacegun without using mana
player.noFallDmg = true; //no damage when falling
player.jumpBoost = true; //can jump higher
player.doubleJump = true; //can double jump
player.noKnockback = true; //no knockback when attacked
player.meleeSpeed += 0.25f; //melee speed of the player
player.statManaMax2 += 80; //adds to the maximum mana of the player
player.ammoCost80 = true; //*ammo cost of player
player.pickSpeed -= 0.2f; //the speed of mining
player.waterWalk = true; //can walk on water
player.thorns = true; //deals damage to attackers
player.difficulty = 0; //difficulty of the character
player.lavaImmune = true; //immune to lava damage
player.breath = (player.breathMax 300); //water breath ((default: 200) (unlimited: -1))
player.jumpAgain = true; //lets you jump infinitely after a double jump
player.invis = true; //lets you be invisible (like the Invisibility Potion). Only hides skin, won't disguise armor
player.rocketTime += 20; //the amount of time rocket boots can be used (a second roughly corresponds to a value of 5, so a value of 100 will last approximately 20 seconds)
player.wingTime += 1; //how long the player can use wings (set to 0 and they can't fly even with wings; set to 1 or higher for longer flight time)
player.pStone = true; //Philosopher's Stone effect
player.ShadowTail = true; //set to true in order for player shadow trails to be drawn every frame
player.ShadowAura = true; //set to true in order for player shadow aura to be drawn every frame
player.socialShadow = true; //it's not the blur of necro armor, it's the "purple rocket boots" given by shadow armor
player.longInvince = true; //increases length of invincibility after taking damage (as granted by the Cross Necklace accessory)
player.immuneTime = 5; //the time that the player is immune to attacks after being damaged
```

## Missing attributes

The following attribute is known to exist but has never been filled in with a working example on this page:

- `player.minionDamage` - *undocumented*

## See also
- [How to Make an Accessory](../../tutorials/accessory.md)
- [How to Make Custom Armor](../../tutorials/custom-armor.md)
- [Item Attributes](item-attributes.md)
- [Buff Attributes](buff-attributes.md)
