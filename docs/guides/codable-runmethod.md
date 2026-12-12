# Using Codable.RunMethod, RunGlobalMethod & More

`Codable.RunMethod` and `Codable.RunGlobalMethod` are methods that call another method described by their parameters. They can be used to:

- Call a method from another person's mod (this is how Avalon's achievements are made).
- Call a custom method on a projectile/NPC from an NPC/player that just spawned it (this is how Poro's Rideable Nyan Cat mod is made).
- Much more.

To get the return value of the method you called, use `Codable.customMethodReturn` (and cast it to the appropriate type - its default type is `object`).

Note: if the return value is an array, use `Codable.customMethodRefReturn` instead (and cast it too - its default type is `object[]`).

## Calling the Methods

### RunMethod

```csharp
Codable.RunMethod(string methodName, object[] parameters)
```

Note: instead of creating a new `object[]` for the parameters, you can just pass all of the parameters directly after `methodName`.

#### Use

(`Pr` represents a projectile.)

```csharp
Pr.RunMethod("SetStuff", new object[] {1, true, new Vector2(2f, 0.3f)});
```

or:

```csharp
Pr.RunMethod("SetStuff", 1, true, new Vector2(2f, 0.3f));
```

### RunGlobalMethod

```csharp
Codable.RunGlobalMethod(string className, string methodName, object[] parameters)
```

Note: if you have a class nested inside a class, you can pass two `className` strings. As with `RunMethod`, instead of creating a new `object[]` for the parameters, you can just pass all of the parameters directly after `methodName`.

All the (primary) classes you can access this way are:

- `ModWorld` (`Global\World.cs`)
- `ModPlayer` (`Global\Player.cs`)
- `ModGeneric` (`Global\Generic.cs`)
- `Global_Item` (`Item\Item.cs`)
- `Global_NPC` (`NPC\NPC.cs`)
- `Global_Projectile` (`Projectile\Projectile.cs`)
- `Global_Tile` (`Tile\Tile.cs`)

#### Use

```csharp
Codable.RunGlobalMethod("ModWorld", "DatClassName", "DoSomething", new object[] {1, true, "abc"});
```

or:

```csharp
Codable.RunGlobalMethod("Global_NPC", "Blahblahblah", 1, false, 0f);
```

## Codable.customMethodReturn

This variable holds the value that the called method returned. You should generally use this to read a result, because `Codable.RunGlobalMethod` and `Codable.RunMethod` themselves only return a `bool`: `true` if the method exists, `false` otherwise.

### Use

(`N` represents an NPC.)

```csharp
if (N.RunMethod("ReturnsAnInt")) {
    int returnValue = (int)Codable.customMethodReturn;
    if (returnValue == 3) {
        // ...
    }
}
```

As mentioned above, use `Codable.customMethodRefReturn` instead if the return value is an array.

## #INCLUDE

`#INCLUDE` is used to pull the contents of another file into your code.

### Use

```csharp
#INCLUDE "FileName.cs"
```

This assumes `FileName.cs` is in the same directory as the `.cs` file where you put this line.

**Nested includes.** Caster and YYYInterfaces include a file that itself contains `#INCLUDE` lines, such as `Spell\Lib\Include.cs`, which is pulled in from `Global\World.cs`. Its paths are written `"../Spell/Lib/Shortcut.cs"`, and those paths only exist when they're resolved from `Global\`, the folder of the top-level file. In the folders checked, every nested include resolves this way (24 of 24), and none resolve from the folder of the file that contains them. So for nested includes, write paths relative to the top-level file's folder. This was checked against the folder layout, not against the compiler.

To include a file from another directory:

```csharp
#INCLUDE "...\FolderName\FileName.cs"
```

Here, `...` stands for your mod's main folder.

Or, to build the path dynamically:

```csharp
String Folder = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments), "My Games", "Terraria", "Codes") + "\\";
#INCLUDE Folder + "FileName.cs"
```

Note: `Folder` here isn't a `string`, but a `String` - a meaningful difference in this context.

## See also

- [How to Be Self-Sufficient (Finding Information Yourself)](finding-information.md)
- [Error Compendium](error-compendium.md)
