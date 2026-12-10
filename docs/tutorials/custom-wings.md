# How to Create Custom Wings

1. Create your wing texture. It's best to base this off of the Angel Wings or Demon Wings sprites if you're doing this for the first time.

2. Create a .ini file for your wings, defining them as an accessory. Here is a basic outline to follow:

```ini
[Stats]
width=24
height=8
type=-1
accessory=True
useAnimation=100
useTime=100
maxStack=1
scale=1
toolTip=Fly anywhere with these wings!
rare=5
value=10000
[Recipe]
Amount=1
needWater=False
Items=1 Wood
Tiles=Workbench
```

3. Create three new folders inside your mod folder: "Global", "Item", and "Gore".

4. Create a new text document inside the "Global" folder, and paste the following into it. Afterwards, save the file as "World.cs".

```csharp
public static int AddWingByTextureName(string tex)
{
    Texture2D TEX = Main.goreTexture[Config.goreID[tex]];
    for (int i = 0; i < Main.wingsTexture.Length; i++)
        if (Main.wingsTexture[i] == TEX) return i;
    Array.Resize(ref Main.wingsTexture, Main.wingsTexture.Length + 1);
    Main.wingsTexture[Main.wingsTexture.Length - 1] = TEX;
    return Main.wingsTexture.Length - 1;
}
```

5. Inside the "Item" folder, create a new text document and paste the following code into it. Save the file as "CustomWings.cs".

```csharp
public static int WINDEX = ModWorld.AddWingByTextureName("Awesome Wings"); //its static because there's no point to initialize this for every single item's instance
public void Effects(Player P)
{
    P.wings = WINDEX;
}
```

6. Now, paste your texture file into both the "Item" and the "Gore" folders. It should be saved as a .png image.

7. Compile the modpack, and enjoy your new creation!

## See also

- [How to Make an Accessory](accessory.md)
- [How to Make a Basic Item](basic-item.md)
- [How to Make Custom Armor](custom-armor.md)
