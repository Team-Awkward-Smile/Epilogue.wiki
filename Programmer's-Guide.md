This guide is intended as a way to get familiar with the code and terminologies used quickly.

# Entities and Actors
"Entities", although rarely used, refers to anything that can be spawned in the game world. This includes the player, enemies, guns, interactive objects, etc. "Actors", similarly to the definition used by Unreal Engine, refers to Entities that can move around and interact with the world. Both the player and enemies are considered Actors, and nothing else.

The player character is a special Actor that can be controlled by the player, while Enemies (usually called NPCs) are Actors controlled by their specific AIs. By inheriting the same base class, they all share a few common features (like HP and collision detection), while adding features unique to their needs (the player character does not need a path-finding Node, for example, while NPCs do).

# State Machines
Each Actor has its own State Machine script and a few State scripts belonging exclusively to them. The State Machine script can be attached to Nodes and controls how each Actor will transition from one State to another, and also how each State behaves while active. This is done by defining the list of available States for the Actor and then defining which State is currently active. Only a single State can be active at a time.

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/49737868/40d00fcd-a65d-43f5-b56c-af8be717ef06)
> Hestmor's State Machine, defining which States can be used by the player

A "State" is a script that controls what an Actor can currently do and to which States it can transition to. For example, Hestmor is able to Crouch while Idle, but not while Jumping. This is because the Idle State allows a transition to the Crouch State, but the Jump State does not.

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

# Signals
To avoid creating a tightly coupled system, Signals should be used whenever one Node needs to interact with another Node that is not it's child (more on this on the next paragraph). The way Godot handles Signals in C# is frankly janky, but we should follow the [latest recommendation](https://docs.godotengine.org/en/latest/tutorials/scripting/c_sharp/c_sharp_signals.html) from the developers. This means using the `+=` and `-=` operators instead of the methods `Connect()` and `Disconnect()`. The main disadvantage of doing this is the inability to use [ConnectFlags](https://docs.godotengine.org/en/latest/classes/class_object.html#enum-object-connectflags) and reacting to a Signal only once. Every Signal connected with `+=` must be disconnected with `-=`, and attempting to connect to a signal more than once will result in an error.

A famous quote to keep in mind is "Call down, Signal up", or, in other words, if you need to call a method from a Node that's a child of the current Node, you can access it directly. Otherwise, a Signal should be used instead. Another way to think about this is: it makes more sense for a parent Node to know and manage it's children (and thus manage when a method needs to be executed) than for the child to know which Nodes are it's parents (giving the child permission to mess with the parent Node freely). Of course this is just a suggestion and the actual implementation may vary depending on the needs, but overall you should avoid coupling two Nodes together if they are not related (e.g. Hestmor and the UI), or if one of them was created at runtime (e.g. Hestmor and a projectile shot by the gun she's currently holding).

To decouple the project even more, Signals that will be listened to by other Nodes should be declared in a special, global, Node. These Nodes are singletons, and are saved at `res://global/singletons/` and end with the suffix `Events` (for example, `GunEvents`, `PlayerEvents`, etc.). Instead of manually triggering a Signal, a Node must call the `EmitSignal` method from the singleton. An example to make things clearer:

> There's a UI Node that displays how many hearts Hestmor currently has. To avoid coupling this Node to Hestmor, we use a Signal that is emitted by Hestmor whenever her HP changes. With this, Hestmor is free to emit this Signal without the need to know if the UI is properly loaded or not.
>
> However, this does not properly fix the coupling issue. Since the Signal is coming from Hestmor, the UI still needs to know how and where to find Hestmor before making the connection. If the UI is loaded before Hestmor, or if there's a situation where the UI is present and Hestmor is not (for instance, during a cutscene), then an error will occur and the connection will not be made. The same thing will also happen if we move the UI or Hestmor to another position in the Scene Tree and forget to update the paths (resulting in the UI trying to find Hestmor in a place she is not).
>
> To fully fix this, the Signal is not emitted by Hestmor herself, but by a special Node called `PlayerEvents`. Every Signal related to the player is emitted by this Node, which is configured to be [loaded automatically](https://docs.godotengine.org/en/stable/tutorials/scripting/singletons_autoload.html) by Godot as soon as the game starts. If a new scene is loaded, this Node will not be deleted. Now, instead of making a connection between the UI and Hestmor, we make one between the UI and PlayerEvents, and PlayerEvents and Hestmor, because we always know where this Node will be in the Scene Tree (it will be a child of "/root"), and also that it will always be loaded first and will never be deleted. Whenever Hestmor's HP changes, she will tell the `PlayerEvents` Node to emit the appropriate Signal, and the UI will be able to react accordingly.
>
> Since now the Nodes are not so coupled, we can load Hestmor without the UI (resulting in a Signal being emitted but not triggering anything), or the UI without Hestmor (resulting in a Signal that will never be emitted), without the risk of errors that break the execution flow and creates weird side effects.

Also remember that it is more performant to use the cached Signal names instead of strings. For example:

``` C#
// Correct, albeit slower, code. More prone to errors
await ToSignal(AnimationPlayer, "animation_finished");
```

The above line works correctly, halting the execution until the signal `animation_finished` is emitted by the Node `AnimationPlayer`. However, performance will be slightly better if we write:

``` C#
// Correct code. It's also faster and safer
await ToSignal(AnimationPlayer, AnimationMixer.SignalName.AnimationFinished);
```

Because the Signal name was cached when the game started, and so no conversions from strings must be done. As a bonus, this also guarantees the Signal name is correct, helping reduce typos and time wasted debugging the code. For example:

``` C#
// Incorrect code that allows the project to compile
await ToSignal(AnimationPlayer, "animaiton_finished");
```

At first glance this seems correct, but at a closer inspection we see that the Signal name is incorrect. Since Godot needs to convert this string into the proper Signal, the project will compile successfully and an error will only occur when this line is executed (since the compiler has no way of knowing if the string corresponds to a Signal or not). By using the cached name, this issue will never occur:

``` C#
// Incorrect code that prevents compilation
await ToSignal(AnimationPlayer, AnimationMixer.SignalName.AnimaitonFinished);
```

The code will not even compile with this error, because there's no property named `AnimaitonFinished`, and so no time will be wasted trying to understand why Godot is complaining about a connection to a Signal that doesn't exist.