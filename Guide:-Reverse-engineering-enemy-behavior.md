The logic determining how enemies/hazards in the game behave is implemented as native code in the Duke Nukem II executable. Reverse-engineering an enemy thus requires understanding the corresponding assembly code. Fortunately, this is relatively easy for the majority of enemies, because the logic is fairly self-contained. There are only a few exceptions featuring unique interactions with the player: The spider, the snake and the ceiling sucker, and all of these have already been reverse-engineered and implemented in RigelEngine.

# Duke Nukem II's actor system

The original Duke Nukem engine is based on the notion of "actors", which are game objects with a visual representation (sprite) and associated behavior. Each type of actor is identified by a numerical ID ("actor ID"). In many cases, the actor ID is equivalent to the numerical ID of the sprite representing the actor. For example, actor ID 134 identifies the walking skeleton enemy. Sprite ID 134 (i.e., index 134 in `ACTRINFO.MNI`) is the visual representation of that actor. See the [`ActorID` enum](https://github.com/lethal-guitar/RigelEngine/blob/3682e3f14e7260f25b428130fcd17b4b1dbf11a2/src/data/actor_ids.hpp#L21) in RigelEngine's code for a list of all actor IDs currently used by RigelEngine (some of the entries only have sprites associated with them, no actor).

The behavior of an actor has up to three parts to it:

1. Update function. A function that is called every frame to update the actor's state. Every actor has this. The function is assigned based on the actor ID.
2. Player collision handler. Code that is executed whenever the actor touches the player. For the majority of actors, this causes damage to the player and does nothing else, but some actors have special behavior (spiders for example).
3. Damage handler. Code that is executed whenever the actor takes damage (from a player's shot, fire bomb fire, or reactor debris). For most actors, this simply defines what effects should happen if the actor is destroyed, but again, some actors have special behavior, like the laser turret (which cannot be destroyed by Duke's normal weapon).

In the majority of cases, 2. and 3. are straightforward. I have some notes about those later on, but let's focus on 1. for now.

To understand the update function, we first need to understand actor state.

## Actor state

For each actor that's currently in the game, the original engine keeps a bit of data in a struct. This structure has the same size for each type of actor. Some fields are general, while some are used in actor-specific ways. The struct looks as follows:

```cpp
struct Actor {
  int16_t id; // current actor ID. Determines which sprite is drawn for the actor
  int8_t animationFrame; // current animation frame to draw for the sprite

  int16_t posX; // position on the game map, in tiles. Determines where the sprite is drawn.
  int16_t posY; // position continued

  uint8_t flags; // a bit-mask determining various properties of the actor. The bits are
                 // interpreted as follows:
                 // 0 (LSB): Always update the actor, even if not on screen
                 // 1      : Set bit 0 (always update) when the actor appears on screen for the 1st time
                 // 2      : Alternative movement (see below)
                 // 3      : Affected by gravity when set
                 // 4      : Destroyed. Actor is skipped during update when bit is set.
  int8_t gravityState; // Current gravity state. 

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
[this spreadsheet](https://docs.google.com/spreadsheets/d/1zI-kjbi3DspsV8EiIySgYhGuXG9VGEhbLdUs71GaBhw/edit?usp=drivesdk). The data in that sheet has been extracted from the executable in an automated fashion, so it should be accurate.

## Actor behavior

### Multi-sprite actors

### Actor movement

### Functions typically called by actor code

# Reverse-engineering example: The walking skeleton enemy