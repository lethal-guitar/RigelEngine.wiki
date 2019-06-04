# Welcome to the RigelEngine wiki!

## Debugging features

While in game, you can:

* press `B` to toggle showing objects' bounding boxes. objects that harm the player on contact will have their box drawn in red, others in green.
* press `C` to toggle showing collision data. This draws yellow lines on top of the map in all the places where tiles are considered solid. It also colors in ladders and climbable pipes.
* press `G` to toggle drawing a tile grid on top of the map
* press `S` to enter single-step mode. This will stop time from advancing in the game, making everything stop. Pressing space bar advances time by exactly one frame. Pressing `S` again goes back to normal.

## Differences to the original Duke Nukem II executable

### Major improvements

* No loading screen when starting a new game/loading a saved game
* Menus are much more responsive
* Multiple sound effects can play at the same time
* Lifted limitations for number of simultaneous explosions/particles/effects on screen

### Fixed bugs

This is a list of bugs that occur in the original Duke Nukem II, but are fixed in Rigel Engine.

* When music playback is disabled, the Apogee Logo movie will keep playing forever until a key is pressed, instead of moving on to the intro movie
* Placing a Blue Guard enemy in the air will cause the game to lock up due to infinite recursion
* The missile ![](https://previews.dropbox.com/p/thumb/AAesWL1oW9lMe1ABVLVbjq-K5aMyrKJLROZFeB70be-S_bNwJG14GdBAPRBESqydO00PCPDZbcxVTn8O6IVuVjn3tK7DheM6UxEevzQMjiDBcKepwHRxRdYhIyxR-9sgSaHPQR88Y_ollW5azNtMtA1oo0XL5OsIfAtlyZ2v0IUjqhQ40KeW6u4Q5RMa3N2pLPqOyl_tSY3BCZGeoQyn06Ttgdd0n9_GQo15ltIEGfFhP3Zh_E1LifEr4OEgHN-1m2uCJqZzsK7VLqEL_YyfbMJuNe86IzTUJAyEX45nTk5aPKyyNKj_K3zVEjWVovSeL76OXScBodGCHRH7Gx0Z7_tL/p.png?fv_content=true&size_mode=5) is missing one frame of animation in its "launch" sequence when shot from the left side