# Wall Tutorial

Making a wall is not much different from making a tile. This tutorial is based on Obsidian54's Ice Wall.

To start, you will need a wall .ini, a sprite, an item .ini, and a sprite for the wall item. In this tutorial, the wall is called "Demonite Wall".

## Making the Wall's .ini

First, make a folder in your modpack called "Wall".

Then, set this in the .ini file:

```ini
[Stats]
id=-1
;Same as the type=-1 for items.
house=true
;So it can be used for housing.
dropName=Demonite Wall
;The item that is dropped by the wall.
blend=-1
;Set to the ID that the wall combines with when laid side to side. Needs to be
-1 for a custom tile to combine itself.
```

## Making the Wall's Picture

If you're not confident spriting from scratch, you can use the default sprite of the Grey Brick Wall as a template. Be sure to leave the blank places blank, or you'll get a messed-up sprite.

## Making the Wall's Item

Put this in the item's .ini (in the Item folder):

```ini
[Stats]
width=12
height=12
;size of your item (hitbox)
type=-1
;for a custom wall
useStyle=1
;general wall-creating items usestyle
useAnimation=15
useTime=15
;Item is used every 1/4 second
maxStack=250
;I think you know this
createWallName=Demonite Brick Wall
;same
consumable=True
;so the item leaves your hands
autoReuse=True
;like all other wall-creating items
useTurn=True
;nothing special, you may turn it to False if you want
;(lets you turn to the wall-create place if True)
scale=1.0
;size of your item (picture)
[Recipe]
Amount=4
needWater=False
Items=1 Demonite Brick
Tiles=Work Bench
;insert what you want
```

Note: don't forget the item sprite for the wall item!

## See also

- [How to Make a Custom Tile](custom-tile.md)
- [Wall Attributes](../reference/attributes/wall-attributes.md)
- [List of Walls](../reference/lists/walls.md)
