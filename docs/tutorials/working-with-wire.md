# Working with Wire

Hey, all! Bobrocket here, and I'm gonna teach you all how to make some pretty cool items that use wire.

## Starting Out

Alright, to start out, we are going to have a lamp: a simple, wired lamp.

Start off by making a basic tile, 1 block wide and 1 block high. Make sure `Shine` is set to `0` in the `.ini` file!

Basic C#:

```csharp
public void Initialize(int x, int y)
{
    X = x;
    Y = y;
}

public void hitWire(int x, int y)
{

}
```

`hitWire` gets triggered when a wire signal hits our tile, and `Initialize` locks the tile's X and Y position in.

Next, we want to control (like a lever) when it lights up and when it doesn't, so we add this:

```csharp
public bool isLighted = false;

public void hitWire(int x, int y)
{
	isLighted = !isLighted;
}
```

Now, whenever the tile gets hit, it'll switch `isLighted` between `true` and `false`.

But that isn't lighting anything! So, let's add a bit more:

```csharp
public void AddLight(int x, int y, ref float r, ref float g, ref float b)
{
    if (isLighted == true)
    {
        r = 1f;
        g = 0.4f;
        b = 0.4f;
    }
}
```

Alright, we added light whenever the `isLighted` bool is set to `true`! If you want a different color, look at the [Tile Light attribute](../reference/attributes/light-attribute.md) for the syntax.

The full code:

```csharp
public void initialize(int x, int y)
{
    X = x;
    Y = y;
}

public void hitWire(int x,int y)
{
    isLighted = !isLighted
}

public void AddLight(int x,int y,ref float r,ref float g,ref float b)
{
    if (isLighted == true)
    {
        r = 1f;
        g = 0.4f;
        b = 0.2f;
    }
}
```

Woo! Our first wire item complete!

## Toggling Other Wire

To successfully power another wire, or to power a block above, you will need some code.

Simply call this:

```csharp
WorldGen.TripWire(i, j + 2); // Will power any wire 2 blocks below the tile's co-ordinates.
```

Syntax:

```csharp
public static void TripWire(int i, int j) // i = x, j = y
```

Alright, that's about all for now with wire. More tutorials will come when possible!

## See also

- [How to Make a Custom Tile](custom-tile.md)
- [How to Create a Custom Interface for Tiles](custom-tile-interface.md)
- [Tile Light Attribute](../reference/attributes/light-attribute.md)
- [Tile Attributes](../reference/attributes/tile-attributes.md)
