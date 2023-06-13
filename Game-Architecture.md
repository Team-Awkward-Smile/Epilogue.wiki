To simplify the process of creating new actors and modify existing ones, we will use the concept of [Composition](https://youtu.be/rCu8vQrdDDI) during development. This is the same concept used by Godot itself with it's Nodes, so the end result shouldn't be too different from what the engine already do.

In short, instead of building one giant class per actor, or one base class and extend it multiple times for each actor, we will create smaller "building blocks", each one responsible for one thing, and one thing only. Later, when creating an actor, we can select which blocks to use depending on which functionalities we need for that actor, and most of the work will be already done.

Some of the Nodes we will need are:

## Health
Controls the maximum and current health points of the actor. Manages the damage received, and emits signals when the actor is damaged and dies.

## Hurtbox
Controls the collision shape the actor will use to be damaged. Responsible for dealing with collisions against damaging entities, and emits signals when damaged that can be used to apply damage to the Health.

## Movement Input
Used by the player character to listen to player inputs and move the character. Responsible for everything movement related (walking, running, jumping, crouching, sliding, etc.).

## Aiming Input
Used by the player character to listen to player inputs and aim the attacks. Responsible for aiming the attacks at the correct position.

## Attack Input
Used by the player character to listen to player inputs and start an attack. Responsible for detecting the input and using the Attack Node (below) to start an attack.

## Attack
Manages the actor's available attacks, such as which animation to use, damage caused, damage type, etc.

## State Machine
A Node to control the current state of the actor. A base script will define the overall behavior, and child Nodes will implement each state independently. A State Machine allow us to write simpler code to control which actions can and cannot be performed by the actor (for example, walking while jumping, or shooting while dead).

## Glory Kill
Used by enemies to allow the player to perform Glory Kills on them. Listens to the Health component, and stuns the actor for a period of time whenever the health drops below a certain threshold (10% by default).

## Base Level
Used as the root Node for every level. Responsible for spawning the player at the correct checkpoint, instantiating the UI, as well as anything else that's shared by all levels.

## Debug Info
Used by the current level to print debug info to the screen. This info can be customized to be useful to the scene it's in (so it can be used to debug bosses, triggers, or anything else than can be printed as text on-screen).

## Checkpoint
Used by an object to set a checkpoint in the current level. Detects collisions against the player, and informs the Base Level Node when this happens so that the checkpoint position is updated.