This guide is intended as a way to get familiar with the code and terminologies used quickly.

# Entities and Actors
"Entities", although rarely used, refers to anything that can be spawned in the game world. This includes the player, enemies, guns, interactive objects, etc. "Actors", similarly to the definition used by Unreal Engine, refers to Entities that can move around and interact with the world. Both the player and enemies are considered Actors, and nothing else.

The player character is a special Actor that can be controlled by the player, while Enemies (usually called NPCs) are Actors controlled by their specific AIs. By inheriting the same base class, they all share a few common features (like HP and collision detection), while adding features unique to their needs (the player character does not need a path-finding Node, for example, while NPCs do).

# State Machines
Each Actor has its own State Machine script and a few State scripts belonging exclusively to them. The State Machine script can be attached to Nodes and controls how each Actor will transition from one State to another, and also how each State behaves while active. This is done by defining the list of available States for the Actor and then defining which State is currently active. Only a single State can be active at a time.

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/49737868/40d00fcd-a65d-43f5-b56c-af8be717ef06)
> Hestmor's State Machine, defining which States can be used by the player

A "State" is a script that controls what an Actor can currently do and to which States it can transition to. For example, Heatmor is able to Crouch while Idle, but not while Jumping. This is because the Idle State allows a transition to the Crouch State, but the Jump State does not.

The State Machine class is configured to use a few methods from Godot's API and "forwards" them to the currently active State. For example, when the State Machine executes it's `_Process()` or `_PhysicsProcess()` methods, it will call, respectively, the `Update()` and `PhysicsUpdate()` methods from the active State. In practice this creates a system that treats the current State as a regular Node that can be swapped at any moment.

Since States do not inherit the `Node` class from Godot's API, they do not have access to the regular methods used to run the game logic. Instead, you must use the methods created for them:

| State Method | Corresponding Godot Method | Description |
| ------------ | -------------------------- | ----------- |
OnStateMachineActivation() | _Ready() | This method is called by the State Machine as soon as it is activated and starts to process the game logic. Since the activation is controlled by the Actor who owns the State Machine, this method works as a `_Ready()` method, running only once and allowing you to access properties from the Actor without the risk of trying to read an object before it's loaded |
| OnEnter() | --- | This method is called whenever the State becomes active. Since this method can be executed many times during the game, only logic that resets variables or similar things should be used here. If you need to run a piece of code only once at the beginning of the State's lifetime, use `OnStateMachineActivation()` |
| Update() | _Process() | This method is called once every frame |
| PhysicsUpdate() | _PhysicsProcess() | This method is called once every physics frame (60 times per seconds, by default, regardless of the actual framerate) |
| OnInput() | _UnhandledInput() | This method is called whenever an Unhandled Input reaches the State Machine. Whenever an input is detected, a few cases are checked first (if the input is interacting with the UI, if the input corresponds to a special action that can be performed, etc.) and is handled if necessary. If the input does not match any cases, it is considered Unhandled and is sent forwards to other Nodes in the Scene Tree. By default, States should only intercept Unhandled Inputs that were not intercepted by anything else |
| OnLeave() | --- | This method is called whenever a State is replaced by another one by the State Machine. Since this method runs every time a State is replaced, it can be used to clean up variables or signals if necessary. This method can also be implemented as an `async` method, allowing you to wait for condition to be met before deactivating the State (for example, waiting for an animation to finish before a new State becomes active) |