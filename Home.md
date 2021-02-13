# Welcome to the RigelEngine wiki!

## Modding capabilities

Like the original DOS executable, Rigel Engine supports replacing individual files from the game's data pack file (`NUKEM2.CMP`). For example, when a file called `L1.MNI` is found next to the `.CMP` file, it will be used instead of the version found inside the `.CMP`. This makes it possible to use existing patches and mods, like the [sunglasses patch](https://forums.duke4.net/topic/8736-sunglass-patch-for-duke-nukem-2).

On top of this, Rigel Engine features enhanced modding support. At the moment, sprites can be replaced with PNG images, which makes it possible to swap in high fidelity versions of enemies and other game objects. The game looks for a folder called `asset_replacements` next to the `.CMP` file. If it exists, it looks for files called `actorX_frameY.png`, with `X` and `Y` being the actor ID and animation frame index, respectively. For each image file that's found, the game will load that file instead of the version in the original game data. 

Further support in this direction is work in progress. Planned so far:

* Replaceable tile sets and backgrounds
* Replaceable music
* Replaceable sound effects

## Info for developers

* [Architecture overview](Architecture-overview)
* [Rendering backend](Rendering-backend)
* [DukeScript](DukeScript)

### Command line options

The most important command line options are:

* `-l`: jump to a specific level. E.g. `-l L5` to play the 5th level of episode 1.
* `--player-pos X,Y`: To be used in combination with `-l`. Places the player at the given position instead of the regular starting point.
* `-s`: skip intro movies, go straight to main menu
* `-h`/`--help`: show all command line options

### Debugging features

To enable debugging features, launch the game with command line option `-d`.

At any time, you can press `F6` to toggle showing a FPS counter.

While in game, you can:
* press `D` to toggle showing some debug info text
* press `B` to toggle showing objects' bounding boxes. objects that harm the player on contact will have their box drawn in red, others in green.
* press `C` to toggle showing collision data. This draws yellow lines on top of the map in all the places where tiles are considered solid. It also colors in ladders and climbable pipes.
* press `G` to toggle drawing a tile grid on top of the map
* press `S` to enter single-step mode. This will stop time from advancing in the game, making everything stop. Pressing space bar advances time by exactly one frame. Pressing `S` again goes back to normal.
* Press `F10` to toggle god mode (player takes no damage).
* Press `F11` to immediately win the current level

## Differences to the original Duke Nukem II executable

RigelEngine aims to match the original gameplay as close as possible, while also improving on the experience in some aspects, and offering optional modern enhancements that wouldn't have been possible on original hardware of the time.

### Improvements

* Sound and music volume can be adjusted
* Display settings can be changed easily (windowed/fullscreen mode, V-Sync on/off etc.)
* Up-scaling always preserves the correct aspect ratio
* No loading screen when starting a new game/loading a saved game
* Menus are much more responsive
* In the "save game" menu, pressing ESC (or gamepad button B) while entering text for a saved game goes back to the list of saved game slots, instead of leaving the "save game" menu.
* Improved gamepad support: Xbox, PS4, and similar controllers are supported out of the box without any calibration or configuration needed.
* A new pause menu allows access to save/load/help/quit menus when using a gamepad (open using start button)
* Multiple sound effects can play at the same time. The original game only allows up to two effects to play simultaneously, and only if the two effects use different hardware components (AdLib/OPL2 vs. Sound Blaster).
* Lifted limitations for number of simultaneous explosions/particles/effects on screen.

### Optional modern enhancements

* Widescreen mode: Uses the full width of the screen to draw the world during gameplay, instead of black bars on the left/right. This alters gameplay, since some enemies can come into view sooner than intended, and hidden parts of the level can become visible.
* Quick saving/loading: Makes it possible to jump back in time to an earlier point while playing a level. Press F5 to save, F7 to load. On a gamepad, press the "select"/"back" button or equivalent. Currently, there is only one save slot, and the saved game will be deleted when quitting the game or finishing the level - the quick save is _not_ stored on disk. This is planned for a future update, though.

### Fixed bugs

This is a list of bugs that occur in the original Duke Nukem II, but are fixed in Rigel Engine.

* When dying while cloaked (e.g. by touching a force field/reactor) and respawning at a checkpoint, Duke stops being cloaked, but the item remains in his inventory, preventing a new cloak from spawning.
* When music playback is disabled, the Apogee Logo movie will keep playing forever until a key is pressed, instead of moving on to the intro movie
* Placing a Blue Guard enemy in the air will cause the game to lock up due to infinite recursion
* The missile is missing one frame of animation in its "launch" sequence when shot from the left side
* The horizontal sliding door actor has incorrect collision initially: The rightmost tile is not solid, and shots can pass through. Once the door has opened and closed once, it behaves correctly.
* The game can crash on some levels when playing on hard difficulty and having music enabled.
* When jumping off an elevator while in the air, Duke can sometimes clip through the elevator when reaching the ground.
* The turkey shows a floating 100 when picked up, even though it doesn't give any score.
* Ammo display wrong when using flame thrower
* Various minor animation glitches

### Preserved bugs

Not all the bugs in the original game have been fixed, in order to keep the experience as close to the original as possible.

* Watch bots (the robot with the big eye that jumps around a lot) can sometimes clip through the ceiling when jumping, damaging Duke even though he should be safe.
* The collectable letters (N, U, K, E, M) each give 10.100 points instead of just 100. Contrary to what the game says, there is no additional 10.000 point bonus when collecting the letters out of order.
* Bonus 6 is awarded if the player destroyed all red boxes with fire bombs inside. If a level doesn't contain any such boxes, the bonus is always awarded. This is not the case for other bonuses (aside from 7).
* Similarly, bonus 7 is awarded if a level does not contain any bonus globes.