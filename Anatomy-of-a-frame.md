# Execution flow

Rendering a frame of RigelEngine starts at `GameSessionMode::updateAndRender`.

TODO expand

# Layers

The following image shows an animation of the various layers making up RigelEngine's rendering being enabled one by one:

![Animation showing different layers of a rendered image](images/rigel-layers-anim.gif)

The layers are:

* Parallax background (backdrop)
* Map background
* Sprites
* Map foreground
* Top-level sprites
* Tile debris
* Particles

# Hud and message display
