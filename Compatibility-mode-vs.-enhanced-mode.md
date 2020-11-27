In order to play back the pre-recorded demo, RigelEngine needs to match the original executable's behavior perfectly. But that includes replicating some bugs, and limitations. For a smoother, more modern experience, RigelEngine also offers an enhanced mode, which removes limitations and fixes bugs, at the cost of not being quite 100 % faithful to the original anymore. This page explains what the differences are.

# Removed limitations [Not implemented yet]

* Unlimited particle effects: The original game can only show up to 320 particles at the same time. In enhanced mode, there is no limitation, resulting in richer effects.
* Unlimited effect sprites: Similar to particles, the original game can only show up to 18 effects like explosions, fire, flying debris etc. In enhanced mode, there is no limitation.
* Unlimited shots: In the original, only 6 shots fired by the player can exist at the same time. There is no limitation in enhanced mode.

It may seem like these limitations are purely visual (aside from the number of shots), but they also affect random number generation and thus impact gameplay. For example, the Blue Guard enemy uses random numbers to decide whether to fire a shot at the player. Imagine that the player is shooting an item box while a Blue Guard is looking at them. The exploding box normally creates particle effects. If the max number of particles is already visible however, then no additional particles will be created, which means that the random number generator will be in a different state when the Blue Guard makes its decision, and the situation might play out differently. This applies to many other enemies as well.

# Fixed bugs

These bugs are replicated in compatibility mode, but fixed in enhanced mode.

* When shooting rockets or normal shots to the left or downwards (i.e. while hanging on a climbing pipe/vine/etc.), the position at which the shot appears is slightly off. With the rocket in particular, this means it takes a little bit longer for shots to reach their target.
* When turning Duke around while crouching/looking up, Duke shifts position slightly.
* When the player fires a shot right before jumping or landing on the ground, it's not possible to fire a shot on the frame following the jumping/landing animation, even though it normally is.
* [Not implemented yet] After shooting off an aggressive prisoner's hand, it still has collision detection with the player's shots during the death animation, which can cause shots to be stopped.

# More consistent gameplay

The following changes aren't really bugs, but cases where the original game is inconsistent in the way certain things happen/work. In enhanced mode, the behavior is made consistent.

* When the fire button is already held down while collecting rapid fire, Duke sometimes starts shooting on the very next frame, sometimes only the frame after the next. In enhanced mode, it always starts on the next frame.
* The majority of enemies consider the player's position to be off by one when the player is facing left. In enhanced mode, none of the enemies do this. This also applies to Duke's radar display.
* [Not implemented yet] For all enemies that make other objects appear, it's inconsistent whether the newly created object will already be active and visible on the same frame that it was created, or one frame later. In enhanced mode, this is consistent.