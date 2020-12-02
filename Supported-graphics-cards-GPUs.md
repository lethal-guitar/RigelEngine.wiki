RigelEngine needs a GPU & driver that support either OpenGL 3.0, or OpenGL ES 2.0. As a very broad rule of thumb, if your hardware is less than 9 years old, it most definitely supports OpenGL 3.0. And even if it's older, it might still work if it's from around 2007/2008.

For [Nvidia GPUs](https://en.wikipedia.org/wiki/List_of_Nvidia_graphics_processing_units), OpenGL 3 support was introduced with the GeForce 8000 series around 2007. Similar for [ATI/AMD](https://en.wikipedia.org/wiki/List_of_AMD_graphics_processing_units) with the Radeon HD 2000 series, also in 2007.

[Intel GPUs](https://en.wikipedia.org/wiki/List_of_Intel_graphics_processing_units) took a bit longer to catch up, with the "Intel HD Graphics" series released in 2011 being the first to support OpenGL 3.0. However, models as old as the GMA 900 series from 2004/2005 apparently support OpenGL ES 2.0 on Linux, which means Rigel can still run on these GPUs (OpenGL ES can easily be used even for Desktop/Laptop GPUs on Linux). This has been [tested successfully](https://github.com/lethal-guitar/RigelEngine/issues/539) on a Laptop featuring an Intel GPU from 2008 (GMA 4500MHD as part of the GM45 Express Chipset).

It might be possible that some older Nvidia/AMD GPUs that only support OpenGL 2.0 would also work with GL ES on Linux, but this hasn't been tested. It's also not known if using GL ES for older GPUs is possible on Windows or Mac, or only on Linux.

