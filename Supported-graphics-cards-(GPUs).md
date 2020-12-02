RigelEngine needs a GPU & driver that support either OpenGL 3.0, or OpenGL ES 2.0. As a very broad rule of thumb, if your hardware is less than 9 years old, it most definitely runs the game. For even older hardware, anything from the 2007/2008 era likely still has a decent chance.

## OpenGL support per vendor

### Desktop/Laptop GPUs

For [Nvidia GPUs](https://en.wikipedia.org/wiki/List_of_Nvidia_graphics_processing_units), OpenGL 3 support was introduced with the GeForce 8000 series around 2007. Similar for [ATI/AMD](https://en.wikipedia.org/wiki/List_of_AMD_graphics_processing_units) with the Radeon HD 2000 series, also in 2007.

[Intel GPUs](https://en.wikipedia.org/wiki/List_of_Intel_graphics_processing_units) took a bit longer to catch up, with the "Intel HD Graphics" series released in 2011 being the first to support OpenGL 3.0. However, models as old as the GMA 900 series from 2004/2005 apparently support OpenGL ES 2.0 on Linux, which means Rigel can still run on these GPUs (OpenGL ES can easily be used even for Desktop/Laptop GPUs on Linux). This has been [tested successfully](https://github.com/lethal-guitar/RigelEngine/issues/539) on a Laptop featuring an Intel GPU from 2008 (GMA 4500MHD as part of the GM45 Express Chipset).

It might be possible that some older Nvidia/AMD GPUs that only support OpenGL 2.0 would also work with GL ES on Linux, but this hasn't been tested. It's also not known if using GL ES for older GPUs is possible on Windows or Mac, or only on Linux. On Windows/Mac, using [ANGLE](https://github.com/google/angle) could potentially be an option.

### Mobile (GL ES) GPUs

OpenGL ES 2.0 was introduced in 2007. It is widely supported on all kinds of hardware, as well as web platforms thanks to WebGL.

## Known working hardware

These are GPUs on which I've personally tested the game.

### Desktop/Laptop

* Nvidia RTX 2080 Ti (2018)
* Nvidia GTX 980 Ti (2015)
* Nvidia GT 710 (2016)
* Intel Iris Graphics (2013)
* Intel HD Graphics 3000 (2011)

### Mobile

* Broadcom Videocore IV (2010)
  * Raspberry Pi model B+
  * Raspberry Pi 3
* Mali-G31 Dvalin (2018)
  * Odroid Go Advance Black Edition

## Would OpenGL 2 support be possible?

RigelEngine could be made to work with OpenGL 2.0, as that version of the API provides almost everything needed aside from framebuffer object support, which is commonly available as an OpenGL extension. This would extend the range of supported hardware even further. But it would also complicate the code, and require some rework. Given that Rigel runs well on OpenGL 2 GPUs when using GL ES, at least on Linux, I didn't see a strong need for this change so far, and would prefer avoiding it in order to keep the code clean. That said, I'm open to contributions on that front, and wouldn't be against including it if there's a strong desire to have it.

## Why do I need 2007-era hardware for a game from 1993?