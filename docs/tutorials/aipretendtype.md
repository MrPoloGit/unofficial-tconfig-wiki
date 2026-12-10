# How to Use aiPretendType

In this guide you will learn how to use two commands: `aiPretendType` and `killPretendType`.

They're both incredibly simple commands, but are effectively arcana, since nobody had documented them before now.

## aiPretendType

Let's start with this one. Say you want to make a recolored Green Laser.

```ini
[Green Laser]
aiStyle=1
alpha=255
friendly=True
height=4
light=0.75
magic=True
penetrate=3
scale=1.4
tileCollide=True
type=20
width=4
```

Now that we've got that, we make a sprite (not covered here), and change `type` to `-1` to allow it to use the sprite:

```ini
[Blue Laser]
aiStyle=1
alpha=255
friendly=True
height=4
light=0.75
magic=True
penetrate=3
scale=1.4
tileCollide=True
type=-1
width=4
```

But wait! Now it falls like an arrow in-game! Nothing but the `type` has changed. This is where `aiPretendType` comes in handy:

```ini
[Blue Laser]
aiStyle=1
aiPretendType=20
alpha=255
friendly=True
height=4
light=0.75
magic=True
penetrate=3
scale=1.4
tileCollide=True
type=-1
width=4
```

Now our Blue Laser shoots straight and true! Just use a projectile's `type` value in `aiPretendType`, and it will copy that projectile's AI patterns.

## killPretendType

What if you want to make that "Magic Mining" projectile from the Projectile Class page's comments actually work? It sounded like a great idea!

```ini
[Magic Mining]
aiStyle=29
alpha=100
friendly=True
height=14
light=0.8
magic=True
penetrate=1
scale=1
tileCollide=True
aiPretendType=["Flamelash"]["Magic Mining"]["aiPretendType"]
type=-1
width=14
```

Now let's examine that. Now that we know how `aiPretendType` works, let's fix that `aiPretendType` line, and the non-existent `aiStyle` 29:

```ini
[Magic Mining]
aiStyle=9
alpha=100
friendly=True
height=14
light=0.8
magic=True
penetrate=1
scale=1
tileCollide=True
aiPretendType=34
type=-1
width=14
```

But wait! That doesn't explode at all! That's where `killPretendType` comes in:

```ini
[Magic Mining]
aiStyle=9
killPretendType=29
alpha=100
friendly=True
height=14
light=0.8
magic=True
penetrate=1
scale=1
tileCollide=True
aiPretendType=34
type=-1
width=14
```

Now that projectile explodes like a good old stick of dynamite!

## See also

- [Projectile Attributes](../reference/attributes/projectile-attributes.md)
- [List of Projectile AI Styles](../reference/lists/projectile-ai-styles.md)
- [List of Projectiles](../reference/lists/projectiles.md)
- [How to Create a Custom AI for NPCs](custom-npc-ai.md)
