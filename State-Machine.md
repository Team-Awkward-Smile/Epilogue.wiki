The State Machine of Hestmor currently looks like this:

``` mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Walk
    Idle --> Run
    Idle --> Crouch
    Idle --> Jump
    Idle --> Fall
    Idle --> Melee_Attack
    Idle --> LookUp
    Idle --> Growl
    Idle --> Vault
    Walk --> Crouch
    Walk --> Jump
    Walk --> Fall
    Walk --> Melee_Attack
    Walk --> Run
    Walk --> Idle
    Run --> Slide
    Run --> Jump
    Run --> Fall
    Run --> Idle
    Run --> Walk
    Run --> Melee_Attack
    Crouch --> Idle
    Jump --> Idle
    Jump --> Fall
    Jump --> Grab_Ledge
    Fall --> Idle
    Fall --> Grab_Ledge
    Slide --> Idle
    Slide --> Jump
    Grab_Ledge --> Fall
    Melee_Attack --> Idle
    LookUp --> Idle
    Growl --> Idle
    Vault --> Idle
```

Here's a more in-depth explanation of each State. Properties tagged with a 📤 are editable from the Editor, allowing their values to be changed without changing the code.

## Idle
The main state. Will trigger the Idle animation on enter. Can transition to the following states:
- **Walk**, when the player moves the character while not facing a wall (moving while facing a wall will maintain the character in the Idle state). The Running condition must not be met
- **Run**, when the player moves the character while not facing a wall (moving while facing a wall will maintain the character in the Idle state). The Running condition must be met
- **Crouch**, when the Crouch key is held down
- **Fall**, when the character leaves ground (for example, if the ground crumbles beneath the character's feet while standing still)
- **Jump**, when the Jump key is pressed
- **Slide**, when the Slide key is pressed
- **Growl**, when the Growl key is pressed
- **Vault**, when the jump key is pressed near a wall that does not reach Hestmor's height

> **Running Condition**: when playing on a controller with the Retro Control Scheme, pressing Select will toggle between Walking and Running. In all other cases, the Run Modifier key must be held

## Walk
Triggers the Walking animation, and applies a horizontal velocity to the character. When playing with a controller, the movement speed is determined by how far you move the analog stick. Moving the analog left/right will linearly speed up Hestmor, until the maximum speed is reached. If the player walks backwards (i.e. in the direction opposite to the direction Hestmor is facing), the walking speed will be reduced by 50%. Can transition to the following states:
- **Idle**, if the player let go of the movement key, or if they try moving towards a wall
- **Jump**, is the Jump key is pressed
- **Crouch**, if the Crouch key is held down
- **Fall**, if the character leaves the ground while moving (walking off of a platform, for example)
- **Run**, if the Running Condition is met while moving

> - **Speed**: 100 📤

> **Running Condition**: when playing on a controller with the Retro Control Scheme, pressing Select will toggle between Walking and Running. In all other cases, the Run Modifier key must be held

## Run
Triggers the Running animation, and applies a horizontal velocity to the character. When playing with a controller, the movement speed is determined by how far you move the analog stick. Moving the analog left/right will linearly speed up Hestmor, until the maximum speed is reached. If the player runs backwards (i.e. in the direction opposite to the direction Hestmor is facing), the running speed will be reduced by 50%. Can transition to the following states:
- **Idle**, if the player let go of the movement key, or if they try moving towards a wall
- **Jump**, is the Jump key is pressed
- **Slide**, if the Crouch key is pressed
- **Fall**, if the character leaves the ground while moving (walking off of a platform, for example)
- **Walk**, if the Running Condition is not met while moving

> **Speed**: 200 📤

> **Running Condition**: when playing on a controller with the Retro Control Scheme, pressing Select will toggle between Walking and Running. In all other cases, the Run Modifier key must be held

## Crouch
Triggers the Crouch animation, reducing the character's Main HitBox size (the HitBox used to determine collision against the world). In the future, will also the character's HurtBox size (the HitBox used to detect attacks that hit the character). While Crouching, the character cannot move. After a short delay, the camera will pan down to show what's beneath the character, and will remain lowered until the Crouch key is released. When this happens, the camera will return to it's original position, ending the State on arrival. Can transition to the following states:
- **Idle**, if the Crouch key is released. The transition will only happen when the camera reaches it's original position

> - **Transition**: 0.4 s to crouch/un-crouch. Other actions are blocked during this time
> - **Camera Movement Start Delay**: 0.5 s 📤
> - **Camera Ending Position**: 75 units below Hestmor
> - **Movement Duration**: 0.5 s 📤
> - **Return Duration**: 0.2 s

## Slide
Triggers the Slide animation. For now, no changes are applied to the character's HitBox, but this will change in the future. When the slide ends, the character's horizontal speed will be reduced by 50% while the Standing Up animation plays. When the slide starts, the value of `FloorMaxAngle` of the character will be set to 0, meaning it cannot go up slopes, and will move faster when going down slopes. After the slide ends, the value of `FloorMaxAngle` will be set to 45, returning the slope interaction to it's default. Can transition to the following states:
- **Idle**, after sliding for the full duration of the state (0.5 second by default), or by pressing the Up key during the slide. 
- **Jump**, by pressing the Jump key while sliding

> - **Speed**: 220 📤
> - **Duration**: 0.5 s 📤
> - **Transition**: 0.3 s to stand up (other actions are blocked during this time)

> **Note**
> Maybe transition to the Fall state if the player slides off of a platform? For now, the slide continues as normal

## Jump
Triggers the animation of the character leaving ground. On enter, the character's horizontal speed is set to 0 as the animation plays. When the animation ends (and thus the character finished the "crouching a little to gain more power" animation), the second part of the animation plays, and the character's horizontal speed will be set to a value according to it's facing position or previous speed. If the Jump happens while Hestmor is moving, it will follow the same direction, allowing the player to jump forwards and backwards. If the Jump happens while standing still, it will move Hestmor forward in the direction she's currently facing. Can transition to the following states:
- **Fall**, if the character's vertical speed increases above 0 (meaning the character is no longer rising from the jump, but falling after reaching it's peak)
- **Idle**, if the character hits the ground while ascending (for example, by jumping towards a slope)
- **Grab Ledge**, if the character touches a ledge. A ledge is a wall that does not reach the full height of the character

> - **Speed**: -400 📤

## Fall
Triggers the animation of the character falling. If the character reaches the ground, the landing animation will play, and only after it is finished the character will transition to the next state. Can transition to the following states:
- **Idle**, if the character touches the ground
- **Grab Ledge**, if the character touches a ledge. A ledge is a wall that touches `HeadRayCast2D` but not `LedgeRayCast2D` positioned a little bit above

> Default Transition: 0.1 s to recover from landing (other actions are blocked during this time)

## Grab Ledge
On enter, Hestmor will stop moving both horizontally and vertically, and the Grabbing Ledge animation will play. If this animation finishes and no input is detected, the Looking animation will start playing. If at any time the Jump key is pressed, the Climbing animation will play, and after it is finished, Hestmor will be moved up the ledge. The implementation is still rough. Can transition to:

- **Idle**, after the Jump key is pressed and Hestmor finishes climbing
- **Fall**, if the Down key is pressed while hanging

## Melee Attack
Still under development. Will trigger the Melee Attack animation, which controls the attack hitbox and duration. Can transition to:
- **Idle**, when the attack animation finishes

## Look Up
No animations exist for this State for now. After a short delay, pans the camera upwards. The camera remains raised until the Look Up key is released, making the camera return to it's original position and ending the State. While this State is active, the player cannot move Hestmor. Can transition to the following states:
- **Idle**, after the Look Up key is released and the camera returns to it's original position

> - **Camera Movement Start Delay**: 0.5 s 📤
> - **Camera Ending Position**: 100 units above Hestmor 📤
> - **Camera Movement Duration**: 0.5 s
> - **Return Duration**: 0.2 s

## Growl
On enter, Hestmor's Current HP will be checked, and a different animation will play out depending on it's value, according to the following table:

HP | Animation
---|-----------
1  | growl_strong
2  | growl_medium
3+ | growl_weak

For now, this difference is purely visual. Can transition to:

- **Idle**, after the animation finishes

## Vault
No animations exist for this State yet, so it's very rough. Performs the Climbing animation used by the Grab Ledge State, and moves Hestmor when the animation finishes. Can transition to:

- **Idle**, after the animation finishes