Like the original DOS executable, Rigel Engine supports replacing individual files from the game's data pack file (`NUKEM2.CMP`) with external files. For example, when a file called `L1.MNI` is found next to the `.CMP` file, it will be used instead of the version found inside the `.CMP`. This makes it possible to use existing patches and mods, like the [sunglasses patch](https://forums.duke4.net/topic/8736-sunglass-patch-for-duke-nukem-2).

On top of this, Rigel Engine features enhanced modding support. At the moment, sprites can be replaced with PNG images, which makes it possible to swap in high fidelity versions of enemies and other game objects. The game looks for a folder called `asset_replacements` next to the `.CMP` file. If it exists, it looks for files called `actorX_frameY.png`, with `X` and `Y` being the actor ID and animation frame index, respectively. For each image file that's found, the game will load that file instead of the version in the original game data. 

Further support in this direction is work in progress. Planned so far:

* Replaceable tile sets and backgrounds
* Replaceable music
* Replaceable sound effects
