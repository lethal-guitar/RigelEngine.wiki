In order to play back the pre-recorded demo, RigelEngine needs to match the original executable's behavior perfectly. But that includes replicating some bugs, and limitations. For a smoother, more modern experience, RigelEngine also offers an enhanced mode, which removes limitations and fixes bugs, at the cost of not being quite 100 % faithful to the original anymore. This page explains what the differences are.

# Removed limitations

* Unlimited particle effects: The original game can only show up to 320 particles at the same time. In enhanced mode, there is no limitation, resulting in richer effects.
* Unlimited effect sprites: Similar to particles, the original game can only show up to 18 effects like explosions, fire, flying debris etc. In enhanced mode, there is no limitation.
* Unlimited shots: In the original, only 6 shots fired by the player can exist at the same time. There is no limitation in enhanced mode

# Fixed bugs

* When shooting rockets or normal shots to the left or downwards (while hanging on a climbing pipe/vine/etc.), the position at which the shot appears is slightly off. With the rocket in particular, this means it takes a little bit longer for shots to reach their target.
* When turning Duke around while crouching/looking up, Duke shifts position slightly.
* Most enemies consider the player's position to shift left/right when the player is turning around in place.
* When the player fires a shot right before jumping or landing on the ground, it's not possible to fire a shot on the frame following the jumping/landing animation, even though it normally is.
* When the fire button is already held down while collecting rapid fire, Duke sometimes starts shooting one frame too late.