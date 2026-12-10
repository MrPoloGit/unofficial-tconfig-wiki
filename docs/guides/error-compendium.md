# Error Compendium

This page lists the most common compile errors from the ModPack Builder, as seen in the wiki chat, along with what they mean and how to fix them. *- Mitchellex*

Certain parts of the error text below are called out in **bold** for reference; the ModPack Builder window itself doesn't format text this way.

## "Cannot Convert" Error

This is probably the most commonly encountered error for moderate modders.

```text
Error compiling C:\Users\Name\Documents\My Games\Terraria\ModPacks\Testing\Item\Crystal Sword.cs
System.Exception: Errors building source code into C:\Users\Name\AppData\Local\Temp\nfvi0h2q.dll
c:\Users\Name\AppData\Local\Temp\nfvi0h2q.0.cs(21,6) : error CS0131: The left-hand side of an assignment must be a variable, property or indexer
c:\Users\Name\AppData\Local\Temp\nfvi0h2q.0.cs(21,6) : error CS0029: Cannot implicitly convert type 'int' to 'bool'
c:\Users\Name\AppData\Local\Temp\nfvi0h2q.0.cs(29,7) : error CS0131: The left-hand side of an assignment must be a variable, property or indexer
c:\Users\Name\AppData\Local\Temp\nfvi0h2q.0.cs(29,7) : error CS0029: Cannot implicitly convert type 'int' to 'bool'
c:\Users\Name\AppData\Local\Temp\nfvi0h2q.0.cs(31,4) : error CS0201: Only assignment, call, increment, decrement, and new object expressions can be used as a statement
   at Terraria.ModPackBuilder.compilePerm(String className, String sourceFile, String type, Boolean save)
   at Terraria.ModPackBuilder.CompileCSCheck(String className, String codePath, String type)
Build failed!
Press Enter to continue
```

So what does this mean? The **error CS####** code is the specific error - the more of these you see, the more familiar you'll get with what each one means. This particular error is saying that somewhere in the file, you used an `int` where a `bool` was expected:

```csharp
player.inventory[player.selectedItem].type == Config.itemDefs.byName["Broken Crystal Sword"].type;
```

This line is causing the error, because `==` is a comparison (returning a `bool`), not an assignment. To fix it, simply remove one of the equals signs if you meant to assign.

A more common way to trigger this same error is accidentally writing something like:

```csharp
player.lifeRegen = true;
```

where `lifeRegen` is actually an `int`, but you assigned a `bool` to it instead. Another way to fix a mismatched type is to explicitly cast it:

```csharp
player.statMana -= (int) 0.05f;
```

## Expected Error

This is probably the most commonly encountered error for beginning modders.

```text
Compiling C:\Users\Name\Documents\My Games\Terraria\ModPacks\Underwater Armor\Item\Underwater Chest Piece.cs
Error compiling C:\Users\Name\Documents\My Games\Terraria\ModPacks\Underwater Armor\Item\Underwater Chest Piece.cs
System.Exception: Errors building source code into C:\Users\Heather\AppData\Local\Temp\anq4e5g5.dll
c:\Users\Name\AppData\Local\Temp\anq4e5g5.0.cs(18,22) : error CS1002: ; expected
   at Terraria.ModPackBuilder.compilePerm(String className, String sourceFile, String type, Boolean save)
   at Terraria.ModPackBuilder.CompileCSCheck(String className, String codePath, String type)
Build failed!
Press Enter to continue
```

The **error CS####** code tells you the specific error. This one means that somewhere in the file, you forgot a semicolon:

```csharp
player.lifeRegen += 2
```

This code is incorrect and will cause an error. The correct version:

```csharp
player.lifeRegen += 2;
```

Because the difference is so small, it's easy to miss, especially in larger blocks of code.

A related error looks like this:

```text
Compiling C:\Users\Name\Documents\My Games\Terraria\ModPacks\Underwater Armor\Item\Underwater Helm.cs
Error compiling C:\Users\Name\Documents\My Games\Terraria\ModPacks\Underwater Armor\Item\Underwater Helm.cs
System.Exception: Errors building source code into C:\Users\Name\AppData\Local\Temp\uer1mosd.dll
c:\Users\Name\AppData\Local\Temp\uer1mosd.0.cs(20,2) : error CS1513: } expected
c:\Users\Name\AppData\Local\Temp\uer1mosd.0.cs(20,2) : error CS1513: } expected
   at Terraria.ModPackBuilder.compilePerm(String className, String sourceFile, String type, Boolean save)
   at Terraria.ModPackBuilder.CompileCSCheck(String className, String codePath, String type)
Build failed!
```

This is another form of the same category of error - in this case it means you're missing a `}`, or have too many `{`. To fix it, look through the `.cs` file and make sure you have the same number of closing braces `}` as opening braces `{`.

## "Terraria Does Not Contain a Definition" Error

This is also a fairly common error.

```text
Compiling C:\Users\Name\Documents\My Games\Terraria\ModPacks\Underwater Armor\Item\Underwater Chest Piece.cs
Error compiling C:\Users\Name\Documents\My Games\Terraria\ModPacks\Underwater Armor\Item\Underwater Chest Piece.cs
System.Exception: Errors building source code into C:\Users\Heather\AppData\Local\Temp\uw1nablx.dll
c:\Users\Name\AppData\Local\Temp\uw1nablx.0.cs(18,10) : error CS1061: 'Terraria.Player' does not contain a definition for 'pstone' and no extension method 'pstone' accepting a first argument of type 'Terraria.Player' could be found (are you missing a using directive or an assembly reference?)
   at Terraria.ModPackBuilder.compilePerm(String className, String sourceFile, String type, Boolean save)
   at Terraria.ModPackBuilder.CompileCSCheck(String className, String codePath, String type)
Build failed!
Press Enter to continue
```

This means the member you referenced doesn't exist, most likely because of a spelling mistake:

```csharp
player.pstone = true;
```

This code is incorrect and will cause an error. The correct version:

```csharp
player.pStone = true;
```

Because the difference is so small (a single letter's case), it's easy to miss, especially in larger blocks of code.

## String Passed to the ParseLine Method Error

This is the only error on this list that affects an `.ini` file directly, and it's fairly uncommon:

```text
Compiling C:\Users\Name\Documents\My Games\Terraria\ModPacks\Underwater Armor\Item\Underwater Chest Piece.cs
String passed to the ParseLine method cannot contain more than one line.
Build failed!
```

This error is a bit confusing, since it points at a `.cs` file even though the actual problem is in your `.ini` file. Because it doesn't affect the `.cs` file directly, it can't point to anything specific - it's usually caused by unknown symbols or disallowed characters in the `.ini` file, for example:

```ini
damage = ÿ„3¢54>ç;
```

The fix is simply to use plain, valid characters:

```ini
damage = 354;
```

Because it's fairly noticeable once you look at the `.ini` file, this ends up being one of the less common errors in practice.

## Already Defines a Member Error

This is a fairly common error.

```text
Compiling C:\Users\Name\Documents\My Games\Terraria\ModPacks\Underwater Armor\Item\Underwater Helm.cs
Error compiling C:\Users\Name\Documents\My Games\Terraria\ModPacks\Underwater Armor\Item\Underwater Helm.cs
System.Exception: Errors building source code into C:\Users\Name\AppData\Local\Temp\edkv0wth.dll
c:\Users\Name\AppData\Local\Temp\edkv0wth.0.cs(17,20) : error CS0111: Type 'Terraria.Underwater_Helm_Item' already defines a member called 'Effects' with the same parameter types
   at Terraria.ModPackBuilder.compilePerm(String className, String sourceFile, String type, Boolean save)
   at Terraria.ModPackBuilder.CompileCSCheck(String className, String codePath, String type)
Build failed!
```

This means you declared the same method signature twice in the same class:

```csharp
public static void Effects(Player player) {
  player.accMerman=true;
  player.statLifeMax=1000;
  player.detectcreature=true;
  player.findTreasure=true;
  player.fireWalk=true;
  player.lavaImmune=true;
  player.nightVision=true;
  player.potionDelay=60;
}
public static void Effects(Player player) {
   int BuffTime = 60;
   if (BuffTime <= 1) {
      BuffTime = 60; {
         player.AddBuff(11,(60),false);
         }
     }
}
```

Both of these declare `public static void Effects(Player player)`, which is what causes the error. The fix is to merge them into a single method body:

```csharp
public static void Effects(Player player) {
  int BuffTime = 60;

  player.accMerman=true;
  player.statLifeMax=1000;
  player.detectcreature=true;
  player.findTreasure=true;
  player.fireWalk=true;
  player.lavaImmune=true;
  player.nightVision=true;
  player.potionDelay=60;
   if (BuffTime <= 1) {
      BuffTime = 60; {
         player.AddBuff(11,(60),false);
         }
     }
}
```

## See also

- [How to Be Self-Sufficient (Finding Information Yourself)](finding-information.md)
- [Updating Mods for New tConfig Versions](../getting-started/updating-mods.md)
- [Using Codable.RunMethod, RunGlobalMethod & More](codable-runmethod.md)
