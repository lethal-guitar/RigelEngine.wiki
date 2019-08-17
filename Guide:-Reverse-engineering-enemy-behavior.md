The logic determining how enemies/hazards in the game behave is implemented as native code in the Duke Nukem II executable. Reverse-engineering an enemy thus requires understanding the corresponding assembly code. Fortunately, this is relatively easy for the majority of enemies, because the logic is fairly self-contained. There are only a few exceptions featuring unique interactions with the player: The spider, the snake and the ceiling sucker, and all of these have already been reverse-engineered and implemented in RigelEngine.

# Duke Nukem II's actor system

The original Duke Nukem engine is based on the notion of "actors", which are game objects with a visual representation (sprite) and associated behavior. Each type of actor is identified by a numerical ID ("actor ID"). In many cases, the actor ID is equivalent to the numerical ID of the sprite representing the actor. For example, actor ID 134 identifies the walking skeleton enemy. Sprite ID 134 (i.e., index 134 in `ACTRINFO.MNI`) is the visual representation of that actor. See the [`ActorID` enum](https://github.com/lethal-guitar/RigelEngine/blob/3682e3f14e7260f25b428130fcd17b4b1dbf11a2/src/data/actor_ids.hpp#L21) in RigelEngine's code for a list of all actor IDs currently used by RigelEngine (some of the entries only have sprites associated with them, no actor).

The behavior of an actor has three parts to it:

1. Update function. A function that is called every frame to update the actor's state. The function is assigned based on the actor ID. This is where the bulk of the reverse-engineering work needs to happen.
2. Player collision handler. Code that is executed whenever the actor touches the player. For the majority of actors, this causes damage to the player and does nothing else, but some actors have special behavior (spiders for example).
3. Damage handler. Code that is executed whenever the actor takes damage (from a player's shot, fire bomb fire, or reactor debris). For most actors, this simply defines what effects should happen if the actor is destroyed, but again, some actors have special behavior, like the laser turret (which cannot be destroyed by Duke's normal weapon).

In the majority of cases, 2. and 3. are straightforward. I have some notes about those later on, but let's focus on 1. for now.

To understand the update function, we first need to understand actor state.

## Actor state

For each actor that's currently in the game, the original engine keeps a bit of data in a struct. This structure has the same size for each type of actor. Some fields are general, while some are used in actor-specific ways. The struct looks as follows:

```cpp
enum class DrawStyle : uint8_t {
  DontDraw = 0, // actor is invisible, and won't collide with the player/projectiles
  Regular = 1,
  FlashingWhite = 2, // used when an actor takes damage
  Translucent = 3 // used for Duke when having the cloaking device
};

struct Actor {
  // current actor ID. Determines which sprite is drawn for the actor. Also determines the actor's
  // collision box, which is always identical to the sprite's size.
  int16_t id;
  int8_t animationFrame; // current animation frame to draw for the sprite

  // position on the game map, in tiles. Determines where the sprite is drawn.
  int16_t posX;
  int16_t posY;

  uint8_t flags; // a bit-mask determining various properties of the actor. The bits are
                 // interpreted as follows:
                 // 0 (LSB): Always update the actor, even if not on screen
                 // 1      : Set bit 0 (always update) when the actor appears on screen for the 1st time
                 // 2      : Alternative movement (see below)
                 // 3      : Affected by gravity when set
                 // 4      : Destroyed. Actor is skipped during update when bit is set.

  // Current gravity state. If gravity is enabled (gravity bit set in flags), this determines
  // how quickly the actor is falling down. It's updated automatically by the engine, so it's often
  // not necessary to do anything with this value in the update function. It can be used to determine
  // if the actor has landed on the ground, however.
  //
  // It can take on the following values:
  //   0 - actor is on the ground. If it was falling previously, this means it has landed.
  //   1 - actor is in the air, but not falling yet
  //   2 - actor is falling with a speed of 1
  //   3 - same as 2
  //   4 - actor is falling with a speed of 2 (max falling speed)
  int8_t gravityState;

  // How to draw the actor's sprite. When set to anything except DrawStyle::Regular, the engine eill
  // reset it back to Regular on the next frame. This means you can make an actor flash white for
  // one frame by setting it to DrawStyle::FlashingWhite, and it will reset back to normal on the next
  // frame.
  DrawStyle drawStyle;

  int16_t health; // how much damage the actor can take before being destroyed

  // actor-specific variables. What exactly these represent is up to the interpretation of the
  // behavior code, i.e. update function etc.
  int16_t var1, var2, var3, var4, var5;
  
  int32_t scoreAwarded; // score given to the player when the actor is destroyed. Not always used,
                        // sometimes this is hardcoded into the damage handler code instead.

  // function pointer to update function goes here
};
```

All the behavior code associated with an actor references the different fields in that struct, so it's important to be familiar with their meaning in order to understand an actor's assembly code.

When an actor is created, all struct fields are initialized according to the actor ID. To see how the different fields are set for different actor IDs, take a look at 
[this spreadsheet](https://docs.google.com/spreadsheets/d/1zI-kjbi3DspsV8EiIySgYhGuXG9VGEhbLdUs71GaBhw/edit?usp=drivesdk). The data in that sheet has been extracted from the executable in an automated fashion.

## Actor rendering

The engine automatically draws a sprite for the actor every frame, using the values for `id`, `animationFrame`, and `drawStyle`. Drawing happens after calling the update function. It's possible to freely change the `id` from the update function, and it will only affect the visual appearance (and collision box). 

Some actors are composes out of multiple sprites. In that case, the update function will call a function to draw additional sprites. Since the update function is called before rendering the actor's sprite, anything drawn from within the update function will appear below the actor's main sprite. These additional components are purely visual, they don't participate in collision detection.

## Other types of game objects

The original Duke Nukem engine features additional game objects which are not actors. These don't have a generic update function. Instead, their behavior is pre-defined. Sometimes, different behaviors can be chosen. The state for these objects is tracked separately from actor state, and they are updated after updating all actors.

### Effect sprites

Effect sprites have a visual representation (sprite) and some pre-defined behavior, like floating upwards. They are mostly used to show visual effects like explosions, smoke and debris. Some effect sprites damage the player on contact (determined based on their sprite id). The fire spawned by fire bombs is an effect sprite, for example.

Effect sprites can be created at any time by calling `spawn_fx_actor`. A delay value can be passed, which delays creation of the effect sprite by the given number of frames. This allows an actor's code to request creation of various effects in a fire-amd-forget manner (e.g. when the actor is destroyed), and the effects will appear over the course of several frames, without the actor code having to manage that process.

### Projectiles

This includes shots fired by the player or by the player's space ship, and debris from destroyed reactors. Deal damage to enemies on collision. How projectiles interact with the map (pass through walls or explode?), their speed and direction etc. all depend on their type.

### Exploding map tiles

Some actions in the game cause destruction of parts of the map. A visual effect consisting of map tiles flying away in all directions embellishes this. The individual flying tiles are tracked separately.

## Actor behavior

### Actor movement



### Functions typically called by actor code

### Collision and damage handler

# Using Ida Pro

Todo: move to beginning

I'm using Ida Pro 5 for reverse-engineering, as it's available for free. Nowadays, you can get Ida 7 as freeware, but the database format isn't compatible with version 5, so I'm sticking to the older version.

I have already spent a lot of time reverse engineering the original executable (registered version), so almost all of the functions and variables are already named, some places have comments. You can download my Ida Pro database file here: TODO link

For the rest of this page, I'm assuming basic familiarity with Ida Pro, and a rough understanding of 16-bit x86 assembly code. Some good starting points to learn about these topics are: TODO

# Reverse-engineering example: The walking skeleton enemy

