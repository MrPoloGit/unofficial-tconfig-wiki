# How to Create a Custom AI for NPCs

W1K's here. This tutorial's purpose is to explain, in the simplest possible way, how to create your own NPC AI from scratch. In this tutorial, we'll be using a Rathalos boss code as a reference (probably one of the simplest AIs, and works pretty much like the Eye of Cthulhu), going through every step of its creation.

## Getting Started

First of all, we need a working NPC. Any kind of NPC will do, but a hostile and, possibly, flying one is suggested.

To get started, we need a `.cs` file for our NPC. In it, we write the AI method, like this:

```csharp
public void AI()
{
}
```

In here, we will write every bit of the NPC's behavior. If we want to use our code alongside the vanilla AI, we need to add this:

```csharp
npc.AI(true);
```

And our code will look like this:

```csharp
public void AI()
{
    npc.AI(true);
}
```

This is just an example - we actually don't need the vanilla code to be executed, so we will not add it to our AI.

**Note:** Using the vanilla AI can cause a lot of problems when also using the `npc.ai` array (we'll talk about it in part 2 of this tutorial), including messed up values, behaviors, and random crashes.

## Part 1: Basic Movement

First of all, our NPC will just stand there if we don't code its movement. Before doing that, we need our NPC to actually target a player. For that, we can give it a target easily using this:

```csharp
npc.TargetClosest(true);
```

Every time this is called, the NPC will target the closest player - meaning that it will set `npc.target` to a player index. We can use this index to look up the player in the `Main.player[]` array. Since we're mostly interested in the position of the targeted player, let's set a local variable to make the rest of our code clearer (and to avoid the cost of looking up the player each time):

```csharp
Vector2 targetPosition = Main.player[npc.target].position; // get a local copy of the targeted player's position
```

Now for movement! Let's make the NPC go left if the targeted player is on its left:

```csharp
if (targetPosition.X < npc.position.X) // if the target is to my left
{
  npc.velocity.X = -8; // then go left full throttle!
}
```

`targetPosition.X` is the targeted player's X position in the world, while `npc.position.X` is the NPC's X position in the world. If the player's X coordinate is lower than the NPC's, it will change the NPC's velocity. The velocity determines how much the X coordinate will decrease every time the AI method is called (pretty much 30-60 times a second). In this case, `npc.velocity.X` will be set to -8, so the X coordinate decreases by 8 units (half a tile) every time, meaning the NPC will move to the left every time the condition is satisfied.

But now there's a problem: setting `npc.velocity.X` to -8 will just make the NPC move in a direction without any kind of acceleration. We can fix this by editing the code like this:

```csharp
if (targetPosition.X < npc.position.X // IF the target is to my left
    && npc.velocity.X > -8) // AND I'm not at max "left" velocity
{
  npc.velocity.X -= 0.22f; // accelerate to the left
}
```

Pretty much everything works the same, except for how the velocity value changes. Now, if `npc.velocity.X` is larger than -8, it will subtract 0.22 from the NPC's actual velocity. In this case, -8 is the max speed and 0.22 is the acceleration value. This progressively increases the NPC's velocity instead of setting the value instantly.

Now that we're done with this, we can do the same to make the NPC follow the player to the right, just changing some values:

```csharp
if (targetPosition.X < npc.position.X // IF the target is to my left
    && npc.velocity.X > -8) // AND I'm not at max "left" velocity
{
  npc.velocity.X -= 0.22f; // accelerate to the left
}

if (targetPosition.X > npc.position.X // IF the target is to my right
    && npc.velocity.X < 8) // AND I'm not at max "right" velocity
{
  npc.velocity.X += 0.22f; // accelerate to the right
}
```

As we can see, in the second case it checks if the player's position is greater than the NPC's, and if the NPC velocity is smaller than 8, it increases the X velocity.

Now that we're done with this, the NPC will actually move left and right following the player, but it can't fly higher or lower yet, so now we'll work on that.

The idea is the same, but Rathalos doesn't directly charge into the player - instead, it flies above him at a certain distance. First, we do the same code, but using Y instead of X:

```csharp
if (targetPosition.Y < npc.position.Y + 300 // IF the target is higher than "300 below my height"
    && npc.velocity.Y > -4) // AND I'm not at max "up" velocity
{
  npc.velocity.Y -= 0.7f; // accelerate up
}

if (targetPosition.Y > npc.position.Y + 300 // IF the target is lower than "300 below my height"
    && npc.velocity.Y < 4) // AND I'm not at max "down" velocity
{
  npc.velocity.Y += 0.7f; // accelerate down
}
```

As you can see, the concept is the same as the X movement, but this time we have `npc.position.Y+300` - this means that the NPC will aim not at the player's exact Y position, but a bit over his head.

This covers the Y movement, but there's still a small problem. Testing it, you'll notice that its vertical movement is quite messy: it will never stop at a certain height, and will instead continuously move up and down in a wavy pattern. We can fix this easily enough:

```csharp
if (targetPosition.Y < npc.position.Y + 300) // IF the target is higher than "300 below my height"
{
  if (npc.velocity.Y < 0 // IF I'm already moving up 
      && npc.velocity.Y > -4) // AND I'm not at max "up" velocity
    npc.velocity.Y -= 0.7f; // THEN accelerate up
  else // otherwise, I'm not moving up already
    npc.velocity.Y -= 0.8f; // THEN accelerate up (faster)
}

if (targetPosition.Y > npc.position.Y + 300) // IF the target is lower than "300 below my height"
{
  if (npc.velocity.Y > 0 // IF I'm already moving down 
      && npc.velocity.Y < 4) // AND I'm not at max "down" velocity
    npc.velocity.Y += 0.7f; // THEN accelerate down
  else // otherwise, I'm not moving down already
    npc.velocity.Y += 0.8f; // THEN accelerate down (faster)
}
```

Two new conditions have been added here. These work pretty simply: if the NPC's target is under it, and its Y velocity is higher than 0 (it's moving down), the velocity increase is the same as before. If the NPC's target is under it but its Y velocity is smaller than 0 (it's moving up), the velocity increases by more than the normal amount. Doing this, the NPC will fly in a straight line with much less Y velocity alteration, so it won't "move in a wavy pattern" anymore.

So, that's pretty much everything about basic NPC movement - let's put it all together:

```csharp
public void AI()
{
  npc.TargetClosest(true);
  Vector2 targetPosition = Main.player[npc.target].position; // get a local copy of the targeted player's position
  if (targetPosition.X < npc.position.X // IF the target is to my left
      && npc.velocity.X > -8) // AND I'm not at max "left" velocity
  {
    npc.velocity.X -= 0.22f; // accelerate to the left
  }
  if (targetPosition.X > npc.position.X // IF the target is to my right
      && npc.velocity.X < 8) // AND I'm not at max "right" velocity
  {
    npc.velocity.X += 0.22f; // accelerate to the right
  }
   
  if (targetPosition.Y < npc.position.Y + 300) // IF the target is higher than "300 below my height"
  {
    if (npc.velocity.Y < 0 // IF I'm already moving up 
        && npc.velocity.Y > -4) // AND I'm not at max "up" velocity
      npc.velocity.Y -= 0.7f; // THEN accelerate up
    else // otherwise, I'm not moving up already
      npc.velocity.Y -= 0.8f; // THEN accelerate up (faster)
  }

  if (targetPosition.Y > npc.position.Y + 300) // IF the target is lower than "300 below my height"
  {
    if (npc.velocity.Y > 0 // IF I'm already moving down 
        && npc.velocity.Y < 4) // AND I'm not at max "down" velocity
      npc.velocity.Y += 0.7f; // THEN accelerate down
    else // otherwise, I'm not moving down already
      npc.velocity.Y += 0.8f; // THEN accelerate down (faster)
  } 

  npc.position += npc.velocity; // update our position using the velocity
}
```

Congrats! You just wrote your first NPC AI! This is all about NPC basic movement. You can use this knowledge to create basic NPCs. The next part can be tricky to understand, so it may require some practice first.

## Part 2: Simple Firing Code

Now we start with something a bit more involved. We have our boss, the code works, and it moves as it must, but it just flies above our character doing nothing at all. Let's fix that by making it fire at us!

First of all, we want our AI to sync perfectly. We need to introduce `npc.ai`, a useful float array that allows us to sync the values we want across clients (if the var becomes "1" on one client, it becomes "1" for every player). There's a limit, though: the array can't go over 4 vars, so we can sync a maximum of 4 vars - but for simple AIs, that's usually plenty. There's a way to break this limit, outside the scope of this tutorial.

So, here we start. We need to decide "when" it will actually fire. The choice here is to make it fire at a regular short interval. To do this, we need a var that works like a timer, increasing at every AI call and then resetting itself when it reaches a certain number, executing what we need to execute (in this case, firing a projectile at the player). Here's a simple example:

```csharp
npc.ai[0]++; //or "npc.ai[0] += 1;", works the same way

if (npc.ai[0] >= 90)
{
// Executed code
npc.ai[0] = 0;
}
```

As you can see, it's pretty simple: it increases `npc.ai[0]` by one every time (0 is used here - remember you can only have 4 vars like this, so `npc.ai[3]` is the limit), checks if `npc.ai[0]` is higher than or equal to 90, runs the code we need, and resets the timer to 0, and so everything repeats. We can use this to create a basic projectile that travels toward the NPC's target.

Now, for the projectile code:

```csharp
​float Speed = 12f;
Vector2 vector8 = new Vector2(npc.position.X + (npc.width / 2), npc.position.Y + (npc.height / 2));
int damage = 30;
int type = Config.projectileID["Flame Shot"];
Main.PlaySound(2, (int) npc.position.X, (int) npc.position.Y, 17);
float rotation = (float) Math.Atan2(vector8.Y-(Main.player[npc.target].position.Y+(Main.player[npc.target].height * 0.5f)), vector8.X-(Main.player[npc.target].position.X+(Main.player[npc.target].width * 0.5f)));
int num54 = Projectile.NewProjectile(vector8.X, vector8.Y,(float)((Math.Cos(rotation) * Speed)*-1),(float)((Math.Sin(rotation) * Speed)*-1), type, damage, 0f, 0);
```

This can be pretty tricky to understand. It creates a float value, `Speed`, that will be the projectile's velocity. It takes the NPC's position (`npc.width` and `npc.height` are added for offset purposes, so the projectile is created at the NPC's center), takes the projectile's type ID (here, a projectile called "Flame Shot" - make sure to create it in your modpack's Projectiles folder), plays a sound at the NPC's position (change the "17" to the ID of the sound you want to play each time the projectile is shot - see [List of Sounds](../reference/lists/sounds.md); delete the entire `Main.PlaySound` call if you don't want a sound), does some trigonometry to make the projectile travel toward the player, and creates the projectile itself.

Now, let's add it to our timer:

```csharp
npc.ai[0]++; //or "npc.ai[0] += 1;", works the same way

if (npc.ai[0] >= 90)
{
​float Speed = 12f;
Vector2 vector8 = new Vector2(npc.position.X + (npc.width / 2), npc.position.Y + (npc.height / 2));
int damage = 30;
int type = Config.projectileID["Flame Shot"];
Main.PlaySound(2, (int) npc.position.X, (int) npc.position.Y, 17);
float rotation = (float) Math.Atan2(vector8.Y-(Main.player[npc.target].position.Y+(Main.player[npc.target].height * 0.5f)), vector8.X-(Main.player[npc.target].position.X+(Main.player[npc.target].width * 0.5f)));
int num54 = Projectile.NewProjectile(vector8.X, vector8.Y,(float)((Math.Cos(rotation) * Speed)*-1),(float)((Math.Sin(rotation) * Speed)*-1), type, damage, 0f, 0);
npc.ai[0] = 0;
}
```

And now let's add it into the entire AI code:

```csharp
public void AI()
{
npc.TargetClosest(true);

if (Main.player[npc.target].position.X < npc.position.X)
{
if (npc.velocity.X > -8) npc.velocity.X -= 0.22f;
}

if (Main.player[npc.target].position.X > npc.position.X)
{
if (npc.velocity.X < 8) npc.velocity.X += 0.22f;
}

if (Main.player[npc.target].position.Y < npc.position.Y+300)
{
if (npc.velocity.Y < 0) // <--
{
if (npc.velocity.Y > -4) npc.velocity.Y -= 0.7f;
}
else npc.velocity.Y -= 0.8f;
}

if (Main.player[npc.target].position.Y > npc.position.Y+300)
{
if (npc.velocity.Y > 0) // <--
{
if (npc.velocity.Y < 4) npc.velocity.Y += 0.7f;
}
else npc.velocity.Y += 0.8f;
}

npc.ai[0]++;

if (npc.ai[0] >= 90)
{
​float Speed = 12f;
Vector2 vector8 = new Vector2(npc.position.X + (npc.width / 2), npc.position.Y + (npc.height / 2));
int damage = 30;
int type = Config.projectileID["Flame Shot"];
Main.PlaySound(2, (int) npc.position.X, (int) npc.position.Y, 17);
float rotation = (float) Math.Atan2(vector8.Y-(Main.player[npc.target].position.Y+(Main.player[npc.target].height * 0.5f)), vector8.X-(Main.player[npc.target].position.X+(Main.player[npc.target].width * 0.5f)));
int num54 = Projectile.NewProjectile(vector8.X, vector8.Y,(float)((Math.Cos(rotation) * Speed)*-1),(float)((Math.Sin(rotation) * Speed)*-1), type, damage, 0f, 0);
npc.ai[0] = 0;
}
}
```

Done! Now our AI will fire a simple projectile at us while flying above our head. This is pretty much everything about NPC firing code. Once you understand how it works, this can be very useful for creating new and unique NPC behaviors. Try it yourself, change some values, and have fun playing with it!

## Part 3: Creating AI Phases

This is the last part of this tutorial, covering how to create different AIs and cycle through them.

This part shows a simple and useful method for using the `npc.ai` array to cycle through different AIs, which can come in handy for complex AIs or bosses. There are two ways to accomplish this. The first is more well-formatted and easy to handle; the second is smaller and uses only one `npc.ai` var, while the first uses two. Let's start with the first one.

### AI Phase Change Using Other Variables

First of all, we need to define a var that will be our "phase definer" - a var we'll use to define the NPC's current phase. In this case, we'll use `npc.ai[1]`.

```csharp
public void AI()
{
npc.TargetClosest(true);

if (npc.ai[1] == 0) // First AI
{
if (Main.player[npc.target].position.X < npc.position.X)
{
if (npc.velocity.X > -8) npc.velocity.X -= 0.22f;
}

if (Main.player[npc.target].position.X > npc.position.X)
{
if (npc.velocity.X < 8) npc.velocity.X += 0.22f;
}

if (Main.player[npc.target].position.Y < npc.position.Y+300)
{
if (npc.velocity.Y < 0)
{
if (npc.velocity.Y > -4) npc.velocity.Y -= 0.7f;
}
else npc.velocity.Y -= 0.8f;
}

if (Main.player[npc.target].position.Y > npc.position.Y+300)
{
if (npc.velocity.Y > 0)
{
if (npc.velocity.Y < 4) npc.velocity.Y += 0.7f;
}
else npc.velocity.Y += 0.8f;
}

npc.ai[0]++;

if (npc.ai[0] >= 90)
{
float Speed = 12f;
Vector2 vector8 = new Vector2(npc.position.X + (npc.width / 2), npc.position.Y + (npc.height / 2));
int damage = 30;
int type = Config.projectileID["Flame Shot"];
Main.PlaySound(2, (int) npc.position.X, (int) npc.position.Y, 17);
float rotation = (float) Math.Atan2(vector8.Y-(Main.player[npc.target].position.Y+(Main.player[npc.target].height * 0.5f)), vector8.X-(Main.player[npc.target].position.X+(Main.player[npc.target].width * 0.5f)));
int num54 = Projectile.NewProjectile(vector8.X, vector8.Y,(float)((Math.Cos(rotation) * Speed)*-1),(float)((Math.Sin(rotation) * Speed)*-1), type, damage, 0f, 0);
npc.ai[0] = 0;
}
}

if (npc.ai[1] == 1) // Second AI
{
// NPC AI HERE
}
}
```

As you can see, there is now a condition check for the first AI's execution, so it will run only if `npc.ai[1]` is equal to 0. If you don't change it, the `npc.ai` array defaults to 0, so the first AI runs by default. A second condition has also been added at the end, which will execute the second AI if `npc.ai[1]` is equal to 1.

Now, we need to decide when the NPC's phase changes. The upside of this method is that you can switch AI whenever you want - a timer is a common choice:

```csharp
npc.ai[2] += 1;
if (npc.ai[2] >= 600)
{
if (npc.npc.ai[1] == 0) npc.ai[1] = 1;
else npc.ai[1] = 0;
}
```

This code makes the AI phase switch from 0 to 1 or 1 to 0 every time the timer var reaches 600 (roughly 10 seconds, since the AI method runs about 60 times per second). Now, let's add it to the entire code:

```csharp
public void AI()
{
npc.TargetClosest(true);

if (npc.ai[1] == 0) // First AI
{
if (Main.player[npc.target].position.X < npc.position.X)
{
if (npc.velocity.X > -8) npc.velocity.X -= 0.22f;
}

if (Main.player[npc.target].position.X > npc.position.X)
{
if (npc.velocity.X < 8) npc.velocity.X += 0.22f;
}

if (Main.player[npc.target].position.Y < npc.position.Y+300)
{
if (npc.velocity.Y < 0)
{
if (npc.velocity.Y > -4) npc.velocity.Y -= 0.7f;
}
else npc.velocity.Y -= 0.8f;
}

if (Main.player[npc.target].position.Y > npc.position.Y+300)
{
if (npc.velocity.Y > 0)
{
if (npc.velocity.Y < 4) npc.velocity.Y += 0.7f;
}
else npc.velocity.Y += 0.8f;
}

npc.ai[0]++;

if (npc.ai[0] >= 90)
{
float Speed = 12f;
Vector2 vector8 = new Vector2(npc.position.X + (npc.width / 2), npc.position.Y + (npc.height / 2));
int damage = 30;
int type = Config.projectileID["Flame Shot"];
Main.PlaySound(2, (int) npc.position.X, (int) npc.position.Y, 17);
float rotation = (float) Math.Atan2(vector8.Y-(Main.player[npc.target].position.Y+(Main.player[npc.target].height * 0.5f)), vector8.X-(Main.player[npc.target].position.X+(Main.player[npc.target].width * 0.5f)));
int num54 = Projectile.NewProjectile(vector8.X, vector8.Y,(float)((Math.Cos(rotation) * Speed)*-1),(float)((Math.Sin(rotation) * Speed)*-1), type, damage, 0f, 0);
npc.ai[0] = 0;
}
}

if (npc.ai[1] == 1) // Second AI
{
// NPC AI HERE
}

npc.ai[2] += 1;
if (npc.ai[2] >= 600)
{
if (npc.ai[1] == 0) npc.ai[1] = 1;
else npc.ai[1] = 0;
}
}
```

This part of the tutorial is a work in progress - the second, more compact method of cycling AI phases (using only one `npc.ai` var) is still to be documented.

## See also

- [Enemy NPC Tutorial](enemy-npc.md)
- [How to Create a Town NPC](town-npc.md)
- [How to Use aiPretendType](aipretendtype.md)
- [List of Sounds](../reference/lists/sounds.md)
- [List of Projectiles](../reference/lists/projectiles.md)
