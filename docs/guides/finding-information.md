# How to Be Self-Sufficient (Finding Information Yourself)

This guide doesn't deal directly with modding. Instead, it's general advice on how to work with tConfig, and how to find information in the code and on the wiki yourself, for whenever a reference page doesn't already have the answer.

## Requirements

- While it's not required, having the decompiled code from the patched tConfig `.exe` is very helpful, as it lets you see all the classes and code from the modded game.
- The same goes for the default `.ini` files.

## How to Find an Item's Type

It's useful to figure out what an item's type (its numeric ID) is, because then you can make items replicate its effects or use a similar graphic. It also tells you what to search for in the source code if you want to see how something works.

### By Name

1. In the default `.ini` files, open the `Item` folder.
2. Locate the item's `.ini` file and open it.
3. Find the `type=` attribute.

### By Graphic

Using the default game graphics, find the matching `item_N.png` file - its number is the item's type.

This is essentially the process used to compile the various [reference lists](../reference/lists/items.md) on this wiki, just done more exhaustively. The same process works for gore and NPCs. For tiles, you have to go in reverse - check by graphic, then filename - because tile filenames are rather cryptic (e.g. `1.ini`, `5.ini`, and so on).

## How to Find a Projectile's Type

Projectiles are a special case, because there isn't a perfect 1:1 ratio between items and projectiles - some are even spawned directly by NPCs. There are a few different methods to find a projectile's type.

### By Name

1. If you know the projectile's name, open the default `.ini` files.
2. Find the projectile's `.ini` file and open it.
3. Locate the `type=` attribute.

### By Graphic

Look through the projectile image files until you find the matching graphic. Projectiles can be tricky, and it may not be obvious which graphic is being used. The filename should look something like `projectile_N.png` - that number is the projectile's type.

### By Item

This only works for items that shoot something, such as the Aquatic Scepter, bows, and guns. It will not work for NPCs, since their projectiles are spawned directly in C# code (specifically, their AI).

1. Open the item's `.ini` file and find the line that says `projectile=`.
2. That value is the type of the projectile it fires.

Again, you can refer to the various reference lists for this information, but if the wiki isn't available for some reason, these methods let you find it yourself.

## How to Find Custom Types

Custom items are loaded from the `.ini` files in your compiled mod. However, they're loaded *after* the normal items, and at that point they exist purely as running code - so how do you find your custom item's type?

If you decompile tConfig and look at its classes, you'll see `Config.cs` and a number of classes such as `ItemHandler.cs` and `ProjectileHandler.cs`. These classes contain dictionaries you can query by name, which return your custom type's integer ID.

### Gore

```csharp
int goreID = Config.goreID["goreName"];
```

### Items

```csharp
int itemID = Config.itemDefs.byName["Item Name"].type;
```

### Projectiles

```csharp
int projID = Config.projDefs.byName["Projectile Name"].type;
```

### NPCs

```csharp
int npcID = Config.npcDefs.byName["NPC Name"].type;
```

### Buffs

```csharp
int buffID = Config.buffID["Buff Name"];
```

### Tiles

```csharp
int tileID = Config.tileDefs.ID["Tile Name"];
```

## How to Find the Original Code for Something

It's commonly asked how to find the original code for a particular item, or what a particular attribute actually does. The answer is always written in the code somewhere - the trick is finding it. This is a method for searching all of the decompiled tConfig code (or the default `.ini` files, or just about anything else text-based) using `cmd.exe` and DOS commands on Windows.

The result is a file listing every appearance of your search word in every file, with line numbers for easy reference. A competing alternative is using the search function of your text editor on each file individually.

### Opening CMD.exe and Preparing for the Search

The most universal way to open `cmd.exe` is the Run command from the Start menu. The appearance and position of Run varies by Windows version, but it's usually visible somewhere after clicking Start in the bottom corner. Once you click Run, type:

```text
cmd
```

and click OK. A black box with white text should pop up.

You'll also need a blank `.txt` file. It doesn't matter where it is or what it's named - you can right-click the desktop and create a New > Text Document.

### CMD Input

You now need to type a long command into the CMD window (the black box). The words in FULL CAPS below are things you change to match your own search; everything else, including quotation marks, must be typed exactly as shown:

```text
for /r "TCONFIG CODE FOLDER PATH" %i in (*.*) do find /n /i "SEARCH WORD" "%i" >> "EMPTY TEXT DOCUMENT PATH"
```

- `TCONFIG CODE FOLDER PATH` is the path on your computer containing all of the decompiled tConfig files (or whatever folder you want to search). Instead of typing this, you can drag that folder onto the black box and CMD will fill in the path for you, quotation marks included.
- `SEARCH WORD` is the word you're searching for. For example, if you want to see what the `isWet` property does, your search word is `isWet`.
- `EMPTY TEXT DOCUMENT PATH` is the file path to the empty text document you made. As above, you can drag the file onto the black box instead of typing its path.

(The original guide included a screenshot of an example command here.)

### Output

Once you type in the command and hit Enter, you'll see a bunch of text fly by. When it's done, open the text document you made - it should be full of information.

- Lines beginning with a run of dashes mark the start of each file that was searched. There's one such line per file. If your search word wasn't found in that file, the output simply moves on to the next file.
- If your search word *was* found, the lines underneath the filename list every place it occurs. The number in brackets on the far left is the line number where the word was found; the rest of the line is the matching line of code itself.

(The original guide included a screenshot of example output here.)

### How to Use This Technique Effectively

#### Using the GoTo Function

Most text editors have a "Go To Line" function, usually under Edit > Go To, or `Ctrl+G`. So when your text document lists a match at line `[7566]`, you can open that file, press `Ctrl+G`, type `7566`, and jump straight to it.

#### Finding the Properties of Items, Projectiles, NPCs, and Other Things

When looking for the properties of a specific thing, your search word usually wants to look like `== ###`, with the number being the item/projectile/NPC's type. For example, to find the code for a Fiery Greatsword, your search word would be:

```csharp
== 121
```

(typed with quotation marks around it in CMD). Remember: a line that says

```csharp
this.type == 121
```

in `Item.cs` refers to a Fiery Greatsword, but that exact same line in `NPC.cs` refers to a Corrupted Slime, since `this` means something different (an `NPC` instance rather than an `Item`) in that file.

#### Finding Out What an Attribute Does

If you want to know exactly what an attribute from the `.ini` files does, type that attribute in as your search word. Your output will be every line of code where that attribute is used, so you know where in the code to look.

#### Finding Out What Things Have a Certain Attribute

This works the same as the above, except you search through the default `.ini` files provided on this wiki instead of the decompiled code - just point `TCONFIG CODE FOLDER PATH` at wherever you keep the default `.ini` files. This is a great way to build a list of every item (or other thing) that has a certain attribute.

## See also

- [Error Compendium](error-compendium.md)
- [Using Codable.RunMethod, RunGlobalMethod & More](codable-runmethod.md)
- [Install Guide](../getting-started/install-guide.md)
