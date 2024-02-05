To make it easier to debug collisions while the game is running, each type of Collision Shape has a unique color. This makes it easier to identify each one and quickly understand how that Collision Shape is used. For example:

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/49737868/060b6eee-9291-44bb-94dc-ad77f5fe5737)

The red, blue, and green Collision Shapes all have different purposes. At a glance, it's also possible to see that the Collision Shapes at the left and right are meant to behave the same way, since they're both colored red.

The colors are shared between all entities in the game, and they are:

## Blue
Blue Collision Shapes are the physical bodies of entities in the game. They are the ones responsible for colliding against one another and the physical simulation. Blue Collision Shapes cannot penetrate one another, so they're used to define the physical space occupied by an entity (Actor or any other object).
Please note that Blue Collision Shapes do not have logic for physical simulation, so an entity with this type of Collision Shape can fly around the screen if needed.

## Green
Green Collision Shapes are used as HurtBoxes. They are responsible for detecting collisions against HitBoxes (see bellow) and reducing the HP of their respective Actors. Only Actors can have green Collision Shapes, and they are only damaged if a HitBox hits a green HurtBox.

## Red
Red Collision Shapes are used as HitBoxes. They are responsible for detecting collisions against HurtBoxes (see above). By default, HitBoxes are only able to collide against HurtBoxes, so they completely ignore collisions against the world or other objects.

## White
White Collision Shapes are shapes that exist but are disabled. For now it's impossible to see their types visually (as all types of Collision Shapes become white when disabled). They do not register collisions against other Collision Shapes, nor other Collision Shapes can collide against it. In short, they are there but do nothing. Disabling a Collision Shape that should be re-enabled later is faster than deleting the shape entirely and having to load a new object when needed (this causes a little bit of visual pollution, and we may update this behavior if needed).

## Yellow
Yellow Collision Shapes represent the area an interactive object can be interacted with.

## Purple
A Purple Collision Shape is used to show the area affected by a Growl. Anything inside the area can be affected by the Growl and react according to their AI script.