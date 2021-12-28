Like the original DOS executable, Rigel Engine supports replacing individual files from the game's data pack file (`NUKEM2.CMP`) with external files. For example, when a file called `L1.MNI` is found next to the `.CMP` file, it will be used instead of the version found inside the `.CMP`. This makes it possible to use existing patches and mods, like the [sunglasses patch](https://forums.duke4.net/topic/8736-sunglass-patch-for-duke-nukem-2).

On top of this, Rigel Engine features enhanced modding support (available as of v0.8.0): Sprites, tile sets, backdrops, sound effects, and music can be replaced with files in modern formats. The game looks for replacement files in a folder called `asset_replacements` next to the `.CMP` file. For each file that's found in that folder, the game will load that file instead of the version in the original game data.

I made a video demonstrating this, and explaining how to use it: https://youtu.be/bqF6EVP2qoA

| Type | Naming scheme | Supported formats | Notes |
| --- | --- | --- | --- |
| Tile sets | `tileset<N>.png` | PNG | `<N>` must match the (hexadecimal) number of the tileset to be replaced. E.g. `tileset2.png` to replace `CZONE2.MNI`, `tilesetA.png` to replace `CZONEA.MNI`, etc. |
| Backdrops | `backdrop<N>.png` | PNG | Just like with tile sets, `backdrop1.png` replaces `DROP1.MNI` etc. |
| Sprites | `actor<N>_frame<F>.png` | PNG | `<N>` is the actor ID and `<F>` is the animation frame. For example, the blue guard enemy has ID 159. To replace all animation frames of that sprite, files named `actor159_frame0.png` up to `actor159_frame12.png` should be provided. |
| Sound effects | `sound<N>.wav` | Wave | `<N>` is the sound effect number, starting at 1. See note below on intro movie sound effects. |
| Music | see notes | Ogg, Mp3, Flac, Opus, Wave, [various module formats](https://github.com/Konstanty/libmodplug/blob/d7ba5efd5816696fba668a23194940f796d62b95/README#L50) | To replace music, the filename needs to match the name of the game's original music file, but with one of the supported formats' extensions instead of `IMF`. E.g. `kickbuta.mp3` to replace `KICKBUTA.IMF`. A variety of file formats is supported, essentially any format supported by the SDL_mixer library. This includes tracker module formats supported by ModPlug. |

## Limitations

* It's currently not possible to replace full screen images like the menu background, episode end screens etc. using PNGs (replacing with files in the original game's format works)
* Graphics for the HUD currently don't support higher resolution replacements

## Intro movie sound effects

To replace the sound effects used in the intro movie (Duke at shooting range), use the following:

* `sound35.wav` - gun shot sound
* `sound36.wav` - gun shot sound (2)
* `sound37.wav` - falling shells
* `sound38.wav` - target moves
* `sound39.wav` - target stops
* `sound40.wav` - "I'm"
* `sound41.wav` - "back"

This is different from the naming of these files in the original game data, and these numbers are not shown in editing tools. I just defined them this way for RigelEngine.

## Notes on image size and aspect ratio

Replacement graphics have no restrictions w.r.t. color, the full RGB spectrum can be used. Files can contain an alpha channel, and will be rendered accordingly. Replacement graphics can either match the resolution of the original graphics, or be higher resolution. The only requirement for high-res replacement files is that the size is an integer multiple of the original size, otherwise the result will look incorrect. This means that e.g. double or triple resolution is fine, but 2.5x is not.

The original game's art assets appear as 16:10 aspect ratio when rendering with square pixels, but will be stretched vertically to appear as 4:3 (non-square pixels). This was how the original game ran on period-appropriate CRT monitors, and RigelEngine reproduces this by stretching graphics accordingly. If you want your replacement graphics to be rendered without this vertical stretching, you can choose appropriate sizes that don't need to be stretched.

For example, let's say we want to replace one of the backdrops. The original art is in 320x200. If we replace with a graphic where the size was scaled by the same amount along both axes, like 640x400, the replacement will be stretched vertically. But if we use a 4:3 replacement like e.g. 640x480, 1280x960, or similar, there is no stretching, and the aspect ratio of our replacement art will be preserved.

If you want to up-scale the original art to use as a basis for a high-res replacement graphic, I recommend scaling by 5 horizontally and by 6 vertically. This gives you a higher res 4:3 equivalent to the original graphic without introducing any artifacts, since both axes are scaled by integer multiples.

## How to extract assets

To extract assets from the original game and convert them to modern formats, various tools can be used. I can recommend [K1n9_Duk3's Enormous Tool](https://k1n9duk3.shikadi.net/duke2edit.html): It's a level editor, but also allows browsing the game's various assets and exporting them. It's also a good source for figuring out the numbers of sound effects etc. Unfortunately, it only runs on Windows.

Some other tools that I'm aware of:

* [Camoto Studio](http://www.shikadi.net/camoto)
* [Wombat Game Tools](https://www.szevvy.com)