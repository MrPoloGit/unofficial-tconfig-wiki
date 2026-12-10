# Biome Spawning Methods

These code snippets are meant to make spawning NPCs in specific biomes easier. Each one defines a boolean condition you can check inside an NPC's `SpawnNPC` hook.

## Grassy Land (No Special Biome)

```csharp
bool nospecialbiome = !Main.player[Main.myPlayer].zoneJungle && !Main.player[Main.myPlayer].zoneEvil && !Main.player[Main.myPlayer].zoneHoly && !Main.player[Main.myPlayer].zoneMeteor && !Main.player[Main.myPlayer].zoneDungeon;
```

Will spawn if the player is in grassy land (i.e. not in any other tracked biome).

## Sky

```csharp
bool sky = nospecialbiome && ((double)y < Main.worldSurface * 0.44999998807907104);
```

Will spawn if the player is in the sky, at the altitude limit where harpies can spawn.

## Surface

```csharp
bool surface = nospecialbiome && !sky && (y <= Main.worldSurface);
```

Will spawn if the player is on the surface in grassy lands.

## Underground

```csharp
bool underground = nospecialbiome && !surface && (y <= Main.rockLayer);
```

Will spawn if the player is underground.

## Underworld

```csharp
bool underworld = (y > Main.maxTilesY - 190);
```

Will spawn if the player is in Hell.

## Cavern

```csharp
bool cavern = nospecialbiome && !sky && !surface && !underground && !underworld && (y <= Main.rockLayer * 25);
```

Will spawn in the cavern layer.

## Underground Jungle

```csharp
bool undergroundJungle = (y >= Main.rockLayer) && !underworld && (y <= Main.rockLayer * 25) && Main.player[Main.myPlayer].zoneJungle;
```

Will spawn in the underground jungle.

## Underground Corruption

```csharp
bool undergroundEvil = (y >= Main.rockLayer) && !underworld && (y <= Main.rockLayer * 25) && Main.player[Main.myPlayer].zoneEvil;
```

Will spawn in the underground corruption.

## Underground Hallow

```csharp
bool undergroundHoly = (y >= Main.rockLayer) && !underworld && (y <= Main.rockLayer * 25) && Main.player[Main.myPlayer].zoneHoly;
```

Will spawn in the underground hallow.

## Desert

```csharp
bool desert = (Main.sandTiles >= 1001);
```

Will spawn in the desert.

## Putting It Together

A spawn code using these examples would be:

```csharp
bool nospecialbiome = !Main.player[Main.myPlayer].zoneJungle && !Main.player[Main.myPlayer].zoneEvil && !Main.player[Main.myPlayer].zoneHoly && !Main.player[Main.myPlayer].zoneMeteor && !Main.player[Main.myPlayer].zoneDungeon;

bool surface = nospecialbiome && !sky && (y <= Main.worldSurface);

public static bool SpawnNPC(int x, int y, int playerID) {
	if (Main.dayTime && surface) {
		if (Main.rand.Next(20) == 0) {
			return true;
		}
	}
	return false;
}
```

## See also

- [Randomization](randomization.md)
- [Making Custom Biomes](../../tutorials/custom-biomes.md)
- [Making a Custom Invasion](../../tutorials/custom-invasion.md)
- [Enemy NPC Tutorial](../../tutorials/enemy-npc.md)
