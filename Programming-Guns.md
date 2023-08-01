As one of the main features of the game, the Gun system was made to be generic enough to create almost any kind of weapon with little effort, while also providing some key functionalities to the guns. This tutorial is aimed at showing how this system work, and what must be done to implement new guns easily.

# The Gun
## The Basics
Ideally, every gun should inherit the `Gun` script. Just by doing this, the vast majority of the work will be done already. As mentioned previously, this system was made generic on purpose, so don't be afraid to create a new script for a gun to implement it's functionalities in more detail. Just remember to make the new script a subclass of `Gun`.

The `Gun` script inherits `RigidBody2D`, the Node used for physical simulations. Because of that, when a gun is spawned, it will be affected by gravity and other physical forces. To work like other guns, the new Node you're creating must be set to Collision Layer 3 (Props), and Collision Mask 4 (World). This means that the physical body of the gun will exist in Layer 4, and will only collide against the world. It is not affected by Actors, triggers, hitboxes, etc.

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/49737868/2fb5aec5-f9f6-4ab5-9d92-d45a78ff3de4)

## Sprite
Next, a `Sprite2D` should be added as a child of the gun. This is pretty self-explanatory, so there's not much to say.

## Collision
Because `Gun` inherits `RigidBody2D`, it requires a `CollisionShape2D` to work properly. Add one as a child of the gun (sibling to the Sprite), and select the most appropriate shape for it. Since this shape will be used for physical simulation, it should match the Sprite as much as possible, to make the player think the Sprite is actually colliding against the world.

## Muzzle
Every gun needs a muzzle, i.e. the place from where the projectiles are shot. Even if the gun you're creating does not have an actual muzzle, a `Node2D` named "Muzzle" must be added as a child of it. Move this Node and place it where the projectiles will be spawned from.

> Note that the name is case sensitive. You MUST add a `Node2D` named exactly "Muzzle" as a child of the gun for it to work properly

## Pickup Range
To allow the player to pick up guns during the game, an `Area2D` must be added as a child of the gun, with another `CollisionShape2D` as a child of it. This shape can (and should) be bigger than the gun's sprite, because this is the area the player must be in contact with to pick the gun. Set the Area's Collision Layer to 7 (Guns) and it's Collision Mask to 1 (Player).

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/49737868/6f54436d-802e-44d5-9c70-bb19271f9207)

## Audio
Half of the joy of shooting guns come from the sounds they make. Add a `AudioStreamPlayer` as a child of the gun to allow it to play sounds during the game.

# The Projectile
To allow for more customization, projectiles are not part of the gun, and should be created in a separate scene. Another base script is available for this task, `Projectile`. Again, feel free to create a new custom script for your projectile, as long as it inherits from this script.

## Setting up
Projectiles are way simpler than guns, and so the time required to create one is smaller as well. To create a new projectile, add an `Area2D` as the root of the new scene, and add a `CollisionShape2D` as a child of it. Add a `Sprite2D` for the projectile's sprite, and set the collision shape to be more or less similar to the sprite. 

The Area2D's Collision Layer must be set to 5 (Hitboxes), and it's Collision Mask to 4 and 6 (World & Hurtboxes). This means that this projectile will exist in the Hurtbox layer, and can collide against the World and hurt other things on-screen.

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/49737868/f4446dbf-3103-426e-8c96-9f86ada089db)

After doing that, all that remains is setting the projectile's data. Those include:
- **Destroy On Hit**: <bool> (will this projectile de-spawn after hitting something?)
- **Speed**: <float> (horizontal speed of the projectile when fired)
- **Damage**: <float> (damage caused by this projectile against those hit by it)
- **Damage Type**: <int> (type of the damage caused by the projectile
- **Vertical Force**: <float> (vertical force applied to the projectile during travel. A positive value will drag the projectile down, while a positive one will make it ascend
- **Life Time**: <float> (how long it takes for the projectile to self-destruct if it doesn't hit anything)

# The Code
Now comes the fun part. Since your new script inherits from `Gun`, a bunch of cool features are available to you. They allow you to create the logic of the gun easily and in an intuitive manner. Every gun has access to the following properties:
- **MaxAmmoCount**: <int> (the number of bullets this gun can hold. Editable from the Editor)
- **ShotsPerMinute**: <float> (the number of projectiles shot per minute. This property is measured like this to make it similar to guns in the real world)
- **TimeSinceLastShot**: <float> (time in seconds since the gun was last fired. This value is automatically incremented, and should be reset to 0 whenever your gun fires)
- **CurrentAmmoCount**: <int> (the current ammo of the gun)
- **TriggerIsPressed**: <bool> (indicates if the player is currently holding down the gun's trigger)
- **ShotDelayPerSecond**: <float> (to make it easier to work with, this value indicates how long, in seconds, it takes for the gun to fire 1 projectile. For example, a gun that fires 120 shots per minute, or 2 shots per second, will have it's `ShotDelayPerSecond` equal to 0.5)
- **ProjectileScene**: <PackedScene> (a reference to the scene used as the projectile)
- **Muzzle**: <Node2D> (a reference to the Node used as the muzzle of the gun)
- **AudioPlayer**: <AudioStreamPlayer> (a reference to the audio player added as a child of the gun)
- **GunEvents**: <GunEvents> (a reference to the singleton responsible for triggering events related to guns

Besides the properties, you also have access to a few methods that are automatically called when needed. The idea is that you can override them to make each gun work differently, but using the same base system. Those are:

## AfterReady
This method is called right before the gun finishes executing it's `_Ready`. Overriding it allows you to initialize variables belonging to the gun you're creating without the risk of overriding the gun's `_Ready` method.

## OnTriggerPress
This method is called during the frame the player presses the trigger. It is executed only once per trigger press, even if the trigger is held down. Any logic that needs to run right before firing should go in here.

## OnTriggerHeld
This method is called at every frame the trigger is held down. Think of it like the gun's `_Process`, where it runs continuously until the trigger is released. Most guns should override this method, but be careful not to execute too many expensive operations here, since they will be run at every frame. If you need to initialize variables, you should probably use `AfterReady()` or `OnTriggerPress()` instead.

## OnTriggerRelease
This method is called during the frame the player released the trigger, and can be use to clean up any leftovers. It only runs once per trigger press, and is the last step of the firing sequence.

# Examples
The best way to learn how it all works is to do it yourself, but here are some examples development to test this system:
- An automatic pistol that fires continuously while the trigger is pressed (using `OnTriggerHeld()` to instantiate the shots)
- A semi-automatic shotgun that fires 5 projectiles with a small randomness in their trajectories whenever the trigger is pressed (using `OnTriggerPress()`, and reducing the ammo count by only 1)
- A minigun that starts firing slowly with a mediocre accuracy, but that gains speed the longer the trigger is held, losing accuracy in the process (using `OnTriggerHeld()` to shoot, and resetting it's shooting speed to the default using `OnTriggerRelease()`)
- A flamethrower that fires invisible circular projectiles, but that spawn a `Line2D` connecting them to make the flames appear as a continuous stream of fire 