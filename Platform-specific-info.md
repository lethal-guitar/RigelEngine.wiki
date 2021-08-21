# Windows

## Requirements

At the moment, the game is only built for 64-bit systems.

I'm regularly testing on Windows 7 and Windows 10. It most likely doesn't run on Windows XP, but I haven't tried.

## Installation

No installation is required, just extract the zip file and place the exe and dll files into a location of your choice. The files can also be moved somewhere else after running the game.

Saved games, options etc. are stored in the `AppData` dir ([more info](https://github.com/lethal-guitar/RigelEngine/wiki/FAQ#where-are-saved-games-settings-etc-stored)).

## Troubleshooting

If you encounter missing DLL errors, install the [Visual Studio 2019 Redistributable](https://aka.ms/vs/16/release/vc_redist.x64.exe).

If the game crashes at startup or fails with an error, this could mean that either your graphics drivers aren't up to date, or that your graphics card doesn't support OpenGL 3.0. See [Supported Graphics cards](https://github.com/lethal-guitar/RigelEngine/wiki/Supported-graphics-cards-(GPUs)) for more info.

# Linux

## Requirements

I've tested the package on the following distros:

* Ubuntu 18.04
* Ubuntu 20.04
* Linux Mint 19 (Mate)
* Linux Mint 20.2 (Cinnamon)
* Debian 10 Buster

In theory, the included binary could run on other distros as long as all dependencies are met. But I haven't tested that. I'm planning to provide a Flatpak in the future for other distros.

## Installation

Either double-click the deb package and use the graphical installer, or run `sudo apt install ./<path-to-package>` (it's important to specify either an absolute path or use the `./` prefix, to make sure `apt` treats it as a file and not a package name).

Once installed, the package can be uninstalled again using `sudo apt remove rigelengine`.

# Mac OS
