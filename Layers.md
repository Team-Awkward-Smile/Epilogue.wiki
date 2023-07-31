To better organize the Nodes used during the game and to improve performance, Godot uses a Layer system for it's collision and navigation. When a Node is assigned to a layer, it will be part of it, and will only interact with Nodes assigned to a Mask layer. For example, if a Node belongs to Layer 0 and it's Mask is set to Layer 1, it will only collide against Nodes present in Layer 1, ignoring every other layer. Nodes with their Mask Layer set to Layer 0 will collide against this Node, without the need to edit anything in this Node after it's implementation is finished.

Each layer is represented by a 32-bit number, and their actual values are meaningless. All that is important are the individual bits. A bit set to 1 will assign the Node to the corresponding Layer.

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/49737868/0898cc07-d187-4fd6-b95c-133fd096c438)

For example, this Node belongs to Layer 1, and is set to collide against Nodes in Layer 4.

To help with identification, each Layer can have a custom name applied to it, and this is the case for Epilogue. The name of a Layer can be displayed by hovering the mouse over it.

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/49737868/2b942971-7d09-4901-bd65-f8e754fab20a)

Even then, here's a breakdown of each layer of the Collision System:

## Collision Layers
1. **Player**: only the collider of the player's body can be assigned to this layer
2. **Enemies**: similar to the previous layer, but only enemies are assigned to this layer
3. **Props**: this layer belongs to any random object that can be interact with during game
4. **World**: the layer of the game world. Any Node colliding against this layer will collide against ground, walls, etc.
5. **Hitboxes**: layer used by the hitbox of attack, i.e. any Area2D that is meant to cause damage to other Actors
6. **Hurtboxes**: layer used by the hurtbox of Actors, i.e. the Area2D responsible to reacting to damage
7. **Guns**: dropped guns are assigned to this layer, to allow the player to interact with them regardless of how crowded their surroundings are
8. Layers 8 through 32 are unassigned for now

> PLEASE assign Nodes properly to each layer. This can greatly reduce the complexity of the game and help us with debugging when we know that, for example, an attack is not set to register a hit against a wall