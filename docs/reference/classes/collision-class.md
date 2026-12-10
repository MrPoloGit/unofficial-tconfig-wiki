# Collision Class

The `Collision` class handles collision detection for the game. An understanding of this class is helpful when creating custom-AI NPCs. This page is fairly new and could use more detail.

## Properties

| Name | Type | Description |
|---|---|---|
| down | bool | *undocumented* |
| up | bool | *undocumented* |

## Methods

### AnyCollision()

```csharp
public static Vector2 AnyCollision(Vector2 Position, Vector2 Velocity, int Width, int Height)
{
}
```

Returns adjusted velocity based on collision with any tile (including the background).

### CanHit()

```csharp
public static bool CanHit(Vector2 Position1, int Width1, int Height1, Vector2 Position2, int Width2, int Height2)
{
}
```

Checks line of sight between two items, players, NPCs, projectiles, or anything else. Very useful for AI.

### DrownCollision()

```csharp
public static bool DrownCollision(Vector2 Position, int Width, int Height, float gravDir = -1f)
{
}
```

*undocumented*

### EmptyTile()

```csharp
public static bool EmptyTile(int i, int j, bool ignoreTiles = false)
{
}
```

*undocumented*

### HitTiles()

```csharp
public static void HitTiles(Vector2 Position, Vector2 Velocity, int Width, int Height)
{
}
```

Checks if there are tiles at the position of `Position + Velocity`, and destroys them if there are.

### HurtTiles()

```csharp
public static Vector2 HurtTiles(Vector2 Position, Vector2 Velocity, int Width, int Height, bool fireImmune = false)
{
}
```

*undocumented*

### LavaCollision()

```csharp
public static bool LavaCollision(Vector2 Position, int Width, int Height)
{
}
```

*undocumented*

### SolidCollision()

```csharp
public static bool SolidCollision(Vector2 Position, int Width, int Height)
{
}
```

*undocumented*

### SolidTiles()

```csharp
public static bool SolidTiles(int startX, int endX, int startY, int endY)
{
}
```

*undocumented*

### StickyTiles()

```csharp
public static Vector2 StickyTiles(Vector2 Position, Vector2 Velocity, int Width, int Height)
{
}
```

*undocumented*

### SwitchTiles()

```csharp
public static bool SwitchTiles(Vector2 Position, int Width, int Height, Vector2 oldPosition)
{
}
```

*undocumented*

### TileCollision()

```csharp
public static Vector2 TileCollision(Vector2 Position, Vector2 Velocity, int Width, int Height, bool fallThrough = false, bool fall2 = false)
{
}
```

Returns adjusted velocity based on collision with tiles (use for most custom NPC AI collisions). If the returned velocity is zero, the velocity was changed by a tile - i.e. the object was slowed down.

### WaterCollision()

```csharp
public static Vector2 WaterCollision(Vector2 Position, Vector2 Velocity, int Width, int Height, bool fallThrough = false, bool fall2 = false)
{
}
```

*undocumented*

### WetCollision()

```csharp
public static bool WetCollision(Vector2 Position, int Width, int Height)
{
}
```

*undocumented*

## See also

- [tConfig Classes & Hooks Overview](tconfig-classes.md)
- [Main Class](main-class.md)
- [Tile Class](tile-class.md)
