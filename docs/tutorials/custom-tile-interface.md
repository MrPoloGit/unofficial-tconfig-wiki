# How to Create a Custom Interface for Tiles

Hey all, Yoraiz0r here.

This tutorial's purpose is to teach you how to create a tile interface, starting from simple to pretty amazing ones, from scratch.

The tutorial will work by a step-by-step method, and we will revise our code here and there to make it prettier towards the end.

## Requirements

Nothing - the tutorial includes both the starting point and the end result.

## Getting Started

First of all, we're going to need a functional tile - a simple one works fine; see [How to Make a Custom Tile](custom-tile.md) for how to make one. This can be just a regular item, crafted from 0 wood (air), that places a tile that looks like a weird chest. If you have your own functional tile, you can use that instead.

Afterwards, you'd need to make a .cs file for your tile interface. This is done by going to the tile folder, making a new file with the .cs extension, with the same name as your tile. In that .cs file, we will write everything that our interface does, and give the player access to that interface from the tile.

So to get started, you will create your own tile interface object. tConfig already has an API for making a convenient interface, so we're going to use it.

You start with this code:

```csharp
public class Tile_Tutorial : Interfaceable
{
// this is where all of the methods of your class will be!
}
```

This is a declaration of your custom interface - you can name your interface however you like; this one is named `Tile_Tutorial`.

In this interface class, we need to make code that generates the interface:

```csharp
    const int Number_Of_Buttons = 3;
    const int Number_Of_Slots = 3;

    public static void Create()
    {
        Config.tileInterface = new InterfaceObj(new Tile_Tutorial(), Number_Of_Slots, Number_Of_Buttons);
        Config.tileInterface.AddText("Title", 400, 270, false, 0.9f,Color.White);
        Config.tileInterface.AddText("Cake", 350, 315, true, 0.9f,Color.White);
        Config.tileInterface.AddText("Pie", 450, 315, true, 0.9f,Color.White);
        Config.tileInterface.AddItemSlot(400,290);
        Config.tileInterface.AddItemSlot(350,335);
        Config.tileInterface.AddItemSlot(450,335);
        OurCustomUpdateFeature();
    }
```

What was done here:

- Added two constant variables. This step was not necessary, but is helpful on big interfaces (such as ones with 40 buttons or slots) - these variables determine how many buttons and item slots your interface will be allowed to have.
- Wrote a `Create()` method. This is what we will call to initialize our special interface, and in it we make all the necessary starting steps.

Deeper analysis of what `Create()` does:

- `Config.tileInterface = new InterfaceObj(new Tile_Tutorial(), Number_Of_Slots, Number_Of_Buttons);` - in tConfig, only one tile interface can be active at a time. We set ours to a new `InterfaceObj`, giving it 3 possible item slots and 3 possible buttons.
- `Config.tileInterface.AddText(...)` (three calls) - this is actually how we add buttons to our interface. A button is created using the `AddText` method, which takes: the button's text (e.g. "Cake"); an X offset in pixels from the left edge of the screen; a Y offset in pixels from the top edge of the screen; a boolean `clickable` (if `false`, the button cannot be clicked unless your code manually changes this value later; if `true`, the button is clickable and will grow slightly when the mouse is over it); a float `scale` size modifier (0.9f here); and a `Color` for the button (white here).
- After adding the text buttons, we add a triplet of matching item slots with `AddItemSlot(x, y)`, following the same X/Y principle as buttons.
- At the end of the creation method, we call a custom method, `OurCustomUpdateFeature();`. In many tile interfaces you will want the interface to change - shape, button colors, button positions, etc. - and keeping those changes in a separate method outside the regular ones will help a lot. For now, have it be empty: `public static void OurCustomUpdateFeature(){}`.

Our code should now look like this:

```csharp
public class Tile_Tutorial : Interfaceable { 
  const int Number_Of_Buttons = 3;
  const int Number_Of_Slots = 3;
   public static void Create() { 
     Config.tileInterface = new InterfaceObj(new Tile_Tutorial(), Number_Of_Slots, Number_Of_Buttons); 
     Config.tileInterface.AddText("Title", 400, 270, false, 0.9f,Color.White); 
     Config.tileInterface.AddText("Cake", 350, 315, true, 0.9f,Color.White); 
     Config.tileInterface.AddText("Pie", 450, 315, true, 0.9f,Color.White); 
     Config.tileInterface.AddItemSlot(400,290); 
     Config.tileInterface.AddItemSlot(350,335); 
     Config.tileInterface.AddItemSlot(450,335); 
     OurCustomUpdateFeature(); 
} 
  public static void OurCustomUpdateFeature() { 
   } 
}
```

Congrats - at this phase, you have already created a tile interface, with 3 item slots and 3 buttons! It does not do anything yet, but it exists. To let the player access this tile interface, we need to write an access method, usually triggered by right-clicking the tile, which is what we are going to do.

```csharp
public void UseTile(Player player, int x, int y) { 
while(Main.tile[x,y].frameX>0) x--; 
while(Main.tile[x,y].frameY>0) y--; 
Tile_Tutorial.Create(); 
Config.tileInterface.SetLocation(new Vector2((float)x,(float)y)); 
Main.playerInventory = true; 
} 
```

There is not much you will want to change here - all we do is create our tile interface, set the place we want it to be at (so that if you move too far away, it will close itself, like when you get away from a chest), and open the player inventory.

Our code should now look like this:

```csharp
public void UseTile(Player player, int x, int y) { 
while(Main.tile[x,y].frameX>0) x--; 
while(Main.tile[x,y].frameY>0) y--; 
Tile_Tutorial.Create(); Config.tileInterface.SetLocation(new Vector2((float)x,(float)y)); 
Main.playerInventory = true; 
} 
public class Tile_Tutorial : Interfaceable { 
const int Number_Of_Buttons = 3; 
const int Number_Of_Slots = 3; 
public static void Create() { 
Config.tileInterface = new InterfaceObj(new Tile_Tutorial(), Number_Of_Slots, Number_Of_Buttons); 
Config.tileInterface.AddText("Title", 400, 270, false, 0.9f,Color.White); 
Config.tileInterface.AddText("Cake", 350, 315, true, 0.9f,Color.White); 
Config.tileInterface.AddText("Pie", 450, 315, true, 0.9f,Color.White); 
Config.tileInterface.AddItemSlot(400,290);
Config.tileInterface.AddItemSlot(350,335); 
Config.tileInterface.AddItemSlot(450,335); 
OurCustomUpdateFeature(); 
} 
public static void OurCustomUpdateFeature() {
 } 
} 
```

Feel free to compile your mod at this point (it will not compile until after `ButtonClicked`, `CanPlaceSlot`, `PlaceSlot`, and `DropSlot` are added later in this tutorial). Place the tile and check the interface out!

## Getting Business Done

So we have our tile interface available, but it does not do anything. For this tutorial, we'll show a brief example of what can be done with tiles. The example will include:

- Checking if there is an item in the cake slot, and no item in the pie slot.
- Checking if there is an item in the pie slot, and no item in the cake slot.

We will also set it so if either button is pressed while you have an item in both slots, both items disappear. Since we are very dependent on our item slots, it's a good idea to set a variable to the result of checking them, so the check only happens once per click rather than many times.

Note: the order in which you make your buttons and slots matters, because they are kept in an array - the order determines the index number of every entry. In our case: 0 is the title button/slot, 1 is the cake button/slot, 2 is the pie button/slot.

```csharp
public void ButtonClicked(int button) { 
OurCustomUpdateFeature(); 
Item[] itemSlots = Config.tileInterface.itemSlots; 
bool I_Have_A_Cake = false; 
bool I_Have_A_Pie = false; 
if(itemSlots[1].stack > 0 && itemSlots[1].type > 0) I_Have_A_Cake = true; 
if(itemSlots[2].stack > 0 && itemSlots[2].type > 0) I_Have_A_Pie = true; 
}
```

Here we define the `ButtonClicked` method, called whenever a button in our interface is clicked. In it, we call our custom update feature (still empty for now), then get to business:

- `Item[] itemSlots = Config.tileInterface.itemSlots;` - a reference to the interface's item slot array.
- `bool I_Have_A_Cake = false; bool I_Have_A_Pie = false;` - two variables tracking whether we have an item in the cake and pie slots.
- The two `if` statements check whether each slot has an item with a stack greater than 0, and set the corresponding variable to `true` if so.

At this point our code looks like this:

```csharp
public void UseTile(Player player, int x, int y) {
while(Main.tile[x,y].frameX>0) x--;
while(Main.tile[x,y].frameY>0) y--;
Tile_Tutorial.Create(); Config.tileInterface.SetLocation(new Vector2((float)x,(float)y));
Main.playerInventory = true;
}
public class Tile_Tutorial : Interfaceable {
const int Number_Of_Buttons = 3;
const int Number_Of_Slots = 3;
public static void Create() {
Config.tileInterface = new InterfaceObj(new Tile_Tutorial(), Number_Of_Slots, Number_Of_Buttons);
Config.tileInterface.AddText("Title", 400, 270, false, 0.9f,Color.White);
Config.tileInterface.AddText("Cake", 350, 315, true, 0.9f,Color.White);
Config.tileInterface.AddText("Pie", 450, 315, true, 0.9f,Color.White);
Config.tileInterface.AddItemSlot(400,290);
Config.tileInterface.AddItemSlot(350,335);
Config.tileInterface.AddItemSlot(450,335);
OurCustomUpdateFeature();
}
public static void OurCustomUpdateFeature() {
}
public void ButtonClicked(int button) {
OurCustomUpdateFeature();
Item[] itemSlots = Config.tileInterface.itemSlots;
bool I_Have_A_Cake = false;
bool I_Have_A_Pie = false;
if(itemSlots[1].stack > 0 && itemSlots[1].type > 0) I_Have_A_Cake = true;
if(itemSlots[2].stack > 0 && itemSlots[2].type > 0) I_Have_A_Pie = true;
}
} 
```

Next, add the logic for what the buttons actually do:

```csharp
if(I_Have_A_Cake && I_Have_A_Pie) { itemSlots[1] = new Item(); itemSlots[2] = new Item(); return; } if(button == 1) { if(I_Have_A_Cake) { itemSlots[2] = (Item)itemSlots[1].Clone(); } if(I_Have_A_Pie) { itemSlots[1] = (Item)itemSlots[2].Clone(); itemSlots[1].stack = itemSlots[1].maxStack; } } if(button == 2) { if(I_Have_A_Cake) { Main.dayTime = !Main.dayTime; } if(I_Have_A_Pie) { itemSlots[2] = new Item(); } }
```

The first thing we do is check if both the cake and pie slots have items, and if so, "reset" the items in their slots and end our checks here (`return`). Otherwise, we execute code for whichever button was clicked:

```csharp
if(button == 1)
{ 
   if(I_Have_A_Cake)
   { 
      itemSlots[2] = (Item)itemSlots[1].Clone(); 
   } 
   if(I_Have_A_Pie)
   {
      itemSlots[1] = (Item)itemSlots[2].Clone(); 
      itemSlots[1].stack = itemSlots[1].maxStack; 
   }
}
```

Since we already know we don't have both slots filled, we simply check whether the cake button was pressed while we have a cake, and execute logic for it; or whether we have a pie, and execute logic for that. The same process repeats for the pie button, with its own logic.

Our code should now look like this:

```csharp
public void UseTile(Player player, int x, int y) { 
while(Main.tile[x,y].frameX>0) x--; 
while(Main.tile[x,y].frameY>0) y--; 
Tile_Tutorial.Create(); Config.tileInterface.SetLocation(new Vector2((float)x,(float)y)); 
Main.playerInventory = true; 
} 
public class Tile_Tutorial : Interfaceable { 
const int Number_Of_Buttons = 3; 
const int Number_Of_Slots = 3; 
public static void Create() { 
Config.tileInterface = new InterfaceObj(new Tile_Tutorial(), Number_Of_Slots, Number_Of_Buttons); 
Config.tileInterface.AddText("Title", 400, 270, false, 0.9f,Color.White); 
Config.tileInterface.AddText("Cake", 350, 315, true, 0.9f,Color.White); 
Config.tileInterface.AddText("Pie", 450, 315, true, 0.9f,Color.White); 
Config.tileInterface.AddItemSlot(400,290); 
Config.tileInterface.AddItemSlot(350,335); 
Config.tileInterface.AddItemSlot(450,335); 
OurCustomUpdateFeature(); 
} 
public static void OurCustomUpdateFeature() { 
} 
public void ButtonClicked(int button) { 
OurCustomUpdateFeature(); 
Item[] itemSlots = Config.tileInterface.itemSlots; 
bool I_Have_A_Cake = false; 
bool I_Have_A_Pie = false; 
if(itemSlots[1].stack > 0 && itemSlots[1].type > 0) I_Have_A_Cake = true; 
if(itemSlots[2].stack > 0 && itemSlots[2].type > 0) I_Have_A_Pie = true; 
if(I_Have_A_Cake && I_Have_A_Pie) { itemSlots[1] = new Item(); 
itemSlots[2] = new Item(); return; 
} 
if(button == 1) { 
if(I_Have_A_Cake) { 
itemSlots[2] = (Item)itemSlots[1].Clone(); 
} 
if(I_Have_A_Pie) { itemSlots[1] = (Item)itemSlots[2].Clone(); 
itemSlots[1].stack = itemSlots[1].maxStack; 
} 
} if(button == 2) 
{ 
if(I_Have_A_Cake) { 
Main.dayTime = !Main.dayTime; 
} 
if(I_Have_A_Pie) { itemSlots[2] = new Item(); 
} 
} 
} 
} 
```

Feel free to compile and test again - you just made your functional tutorial interface, and its code is pretty clean too!

## Fancying It Up

At this point, we should probably add some more things to the code. They're a bit unnecessary, but they're required for the file to compile from this point on, and you'll probably want them regardless:

```csharp
    public bool CanPlaceSlot(int slot, Item mouseItem)
    {
        OurCustomUpdateFeature();
        return true;
    }

    public void PlaceSlot(int slot)
    {
        OurCustomUpdateFeature();
    }

    public bool DropSlot(int slot)
    {
        Item[] itemSlots = Config.tileInterface.itemSlots;
        if(itemSlots[slot].stack >= 1) return true;
        return false;
    }
```

- `CanPlaceSlot` lets you control whether a player is allowed to place something in the slot they addressed. An example use would be stopping the player from placing an item in the cake slot if there's already an item in the pie slot.
- `PlaceSlot` is called after, and only if, `CanPlaceSlot` returned `true`. This lets you change things after an item is placed - for example, if a player places a cursed torch in your interface, you could make the player explode.
- `DropSlot` is called for every slot once the interface is closed. This controls which items are dropped out of the interface and which are not - for example, if an item has a stack of less than 2, you might not want to drop it when the interface is closed (note: the item is not kept by the interface either way - it's simply not dropped into the world).

Now, let's go back to our empty `OurCustomUpdateFeature()`. Here's an example of how you can really spruce up the level of your interface's prettiness with this method:

```csharp
    public static void OurCustomUpdateFeature()
    {

        Color[] buttonColors = Config.tileInterface.buttonColor;
        bool[] ButtonIsClickable = Config.tileInterface.buttonClickable;
        string[] ButtonTexts = Config.tileInterface.buttonText;

        Item[] itemSlots = Config.tileInterface.itemSlots;
        bool I_Have_A_Cake = false;
        bool I_Have_A_Pie = false;
        if(itemSlots[1].stack > 0 && itemSlots[1].type > 0) I_Have_A_Cake = true;
        if(itemSlots[2].stack > 0 && itemSlots[2].type > 0) I_Have_A_Pie = true;
       
        if(I_Have_A_Cake && I_Have_A_Pie)
        {
            buttonColors[1] = Color.Red;
            buttonColors[2] = Color.Red;
            if(itemSlots[1].type == Config.itemDefs.byName["Wood"].type && itemSlots[1].stack > 0)
            {
                buttonColors[0] = Color.Pink;
                ButtonIsClickable[0] = true;
                ButtonTexts[0] = "Yorai Thinks W1k Likes CAKEZ!";
            }
            else
            {
                buttonColors[0] = Color.White;
                ButtonIsClickable[0] = false;
                ButtonTexts[0] = "Title";
            }
            return;
        }
        else
        {
            buttonColors[0] = Color.White;
            ButtonIsClickable[0] = false;
            ButtonTexts[0] = "Title";
        }

        if(I_Have_A_Cake)
        {
            buttonColors[1] = Color.Yellow;
            buttonColors[2] = Color.Blue;
            return;
        }

        if(I_Have_A_Pie)
        {
            buttonColors[1] = Color.Green;
            buttonColors[2] = Color.Purple;
            return;
        }

        buttonColors[1] = Color.White;
        buttonColors[2] = Color.White;
    }
```

Here we do quite a few things:

```csharp
        Color[] buttonColors = Config.tileInterface.buttonColor;
        bool[] ButtonIsClickable = Config.tileInterface.buttonClickable;
        string[] ButtonTexts = Config.tileInterface.buttonText;
```

These three lines give us control over the colors of the interface buttons, which buttons are clickable, and what text is displayed on them.

```csharp
        Item[] itemSlots = Config.tileInterface.itemSlots;
        bool I_Have_A_Cake = false;
        bool I_Have_A_Pie = false;
        if(itemSlots[1].stack > 0 && itemSlots[1].type > 0) I_Have_A_Cake = true;
        if(itemSlots[2].stack > 0 && itemSlots[2].type > 0) I_Have_A_Pie = true;
```

By now you're familiar with what these lines do - we check our cake/pie logic again.

```csharp
        if(I_Have_A_Cake && I_Have_A_Pie)
        {
            buttonColors[1] = Color.Red;
            buttonColors[2] = Color.Red;
            if(itemSlots[1].type == Config.itemDefs.byName["Wood"].type && itemSlots[1].stack > 0)
            {
                buttonColors[0] = Color.Pink;
                ButtonIsClickable[0] = true;
                ButtonTexts[0] = "Yorai Thinks W1k Likes CAKEZ!";
            }
            else
            {
                buttonColors[0] = Color.White;
                ButtonIsClickable[0] = false;
                ButtonTexts[0] = "Title";
            }
            return;
        }
        else
        {
            buttonColors[0] = Color.White;
            ButtonIsClickable[0] = false;
            ButtonTexts[0] = "Title";
        }
```

If we have both a cake and a pie, we set the color of both buttons to red to signal danger - if you click something while holding both, they're both gone! We also added an easter egg: if you have wood in the cake slot and an item in the pie slot, the title changes color, text, and becomes clickable. We also added the logic to turn the title back to its regular state otherwise.

```csharp
        if(I_Have_A_Cake)
        {
            buttonColors[1] = Color.Yellow;
            buttonColors[2] = Color.Blue;
            return;
        }

        if(I_Have_A_Pie)
        {
            buttonColors[1] = Color.Green;
            buttonColors[2] = Color.Purple;
            return;
        }

        buttonColors[1] = Color.White;
        buttonColors[2] = Color.White;
```

At this point we again know we don't have both items, because if we did, the `return` in the easter-egg section above would already have stopped us from reaching this part of the code. So: if we only have an item in the cake slot, color the cake button yellow and the pie button blue, then return. The same logic repeats for the pie - if there's no cake, there's no return yet, so we reach the pie's code. If we have neither (and so never returned), turn both buttons back to white.

Also, remember that we made the title button clickable? Let's add a function for that. In `ButtonClicked`, add:

```csharp
        if(button == 0)
        {
            Main.player[Main.myPlayer].KillMe(9001,1,false," Tried to take the cake!");
            return;
        }
```

This will kill the player with a damage level of over 9000 (literally)!

Your complete code should now look like this:

```csharp
public void UseTile(Player player, int x, int y)
{
    while(Main.tile[x,y].frameX>0) x--;
    while(Main.tile[x,y].frameY>0) y--;

    Tile_Tutorial.Create();
    Config.tileInterface.SetLocation(new Vector2((float)x,(float)y));

    Main.playerInventory = true;
}




public class Tile_Tutorial : Interfaceable
{
    const int Number_Of_Buttons = 3;
    const int Number_Of_Slots = 3;

    public static void Create()
    {
        Config.tileInterface = new InterfaceObj(new Tile_Tutorial(), Number_Of_Slots, Number_Of_Buttons);
        Config.tileInterface.AddText("Title", 400, 270, false, 0.9f,Color.White);
        Config.tileInterface.AddText("Cake", 350, 315, true, 0.9f,Color.White);
        Config.tileInterface.AddText("Pie", 450, 315, true, 0.9f,Color.White);
        Config.tileInterface.AddItemSlot(400,290);
        Config.tileInterface.AddItemSlot(350,335);
        Config.tileInterface.AddItemSlot(450,335);
        OurCustomUpdateFeature();
    }

    public void ButtonClicked(int button)
    {
        OurCustomUpdateFeature();
        Item[] itemSlots = Config.tileInterface.itemSlots;
        bool I_Have_A_Cake = false;
        bool I_Have_A_Pie = false;

        if(itemSlots[1].stack > 0 && itemSlots[1].type > 0) I_Have_A_Cake = true;
        if(itemSlots[2].stack > 0 && itemSlots[2].type > 0) I_Have_A_Pie = true;
       


        if(button == 0)
        {
            Main.player[Main.myPlayer].KillMe(9001,1,false," Tried to take the cake!");
            return;
        }


        if(I_Have_A_Cake && I_Have_A_Pie)
        {
            itemSlots[1] = new Item();
            itemSlots[2] = new Item();
            return;
        }
       
        if(button == 1)
        {
            if(I_Have_A_Cake)
            {
                itemSlots[2] = (Item)itemSlots[1].Clone();
            }
            if(I_Have_A_Pie)
            {
                itemSlots[1] = (Item)itemSlots[2].Clone();
                itemSlots[1].stack = itemSlots[1].maxStack;
            }
        }

        if(button == 2)
        {
            if(I_Have_A_Cake)
            {
                Main.dayTime = !Main.dayTime;
            }   
            if(I_Have_A_Pie)
            {
                itemSlots[2] = new Item();
            }  
        }
    }

    public bool CanPlaceSlot(int slot, Item mouseItem)
    {
        OurCustomUpdateFeature();
        return true;
    }

    public void PlaceSlot(int slot)
    {
        OurCustomUpdateFeature();
    }

    public bool DropSlot(int slot)
    {
        Item[] itemSlots = Config.tileInterface.itemSlots;
        if(itemSlots[slot].stack >= 1) return true;
        return false;
    }

    public static void OurCustomUpdateFeature()
    {

        Color[] buttonColors = Config.tileInterface.buttonColor;
        bool[] ButtonIsClickable = Config.tileInterface.buttonClickable;
        string[] ButtonTexts = Config.tileInterface.buttonText;

        Item[] itemSlots = Config.tileInterface.itemSlots;
        bool I_Have_A_Cake = false;
        bool I_Have_A_Pie = false;
        if(itemSlots[1].stack > 0 && itemSlots[1].type > 0) I_Have_A_Cake = true;
        if(itemSlots[2].stack > 0 && itemSlots[2].type > 0) I_Have_A_Pie = true;
       
        if(I_Have_A_Cake && I_Have_A_Pie)
        {
            buttonColors[1] = Color.Red;
            buttonColors[2] = Color.Red;
            if(itemSlots[1].type == Config.itemDefs.byName["Wood"].type && itemSlots[1].stack > 0)
            {
                buttonColors[0] = Color.Pink;
                ButtonIsClickable[0] = true;
                ButtonTexts[0] = "Yorai Thinks W1k Likes CAKEZ!";
            }
            else
            {
                buttonColors[0] = Color.White;
                ButtonIsClickable[0] = false;
                ButtonTexts[0] = "Title";
            }
            return;
        }
        else
        {
            buttonColors[0] = Color.White;
            ButtonIsClickable[0] = false;
            ButtonTexts[0] = "Title";
        }

        if(I_Have_A_Cake)
        {
            buttonColors[1] = Color.Yellow;
            buttonColors[2] = Color.Blue;
            return;
        }

        if(I_Have_A_Pie)
        {
            buttonColors[1] = Color.Green;
            buttonColors[2] = Color.Purple;
            return;
        }

        buttonColors[1] = Color.White;
        buttonColors[2] = Color.White;
    }
}
```

At this point you have completed the tutorial tile interface, and it's even fancy! Feel free to experiment further from here.

Summary of the finished interface's behavior:

- If you click the cake button, the pie slot will generate a copy of the cake slot.
- If you click the pie button, the time of day will switch (from day to night).
- If you click the cake button, the cake slot will generate a copy of the pie slot, and set the stack to its maximum size.
- If you click the pie button, the pie slot item will disappear.

## See also

- [How to Make a Custom Tile](custom-tile.md)
- [tConfig Classes & Hooks Overview](../reference/classes/tconfig-classes.md)
