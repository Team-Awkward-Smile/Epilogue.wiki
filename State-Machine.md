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
    Grab_Ledge --> Climb_Ledge
    Climb_Ledge --> Idle
    Melee_Attack --> Idle
    LookUp --> Idle
```

Here's a more in-depth explanation of each State. Properties tagged with a 📤 are editable from the Editor, allowing their values to be changed without changing the code.

## Idle
The main state. Will trigger the Idle animation on enter. Can transition to the following states:
- **Walk**, when the player moves the character while not facing a wall (moving while facing a wall will maintain the character in the Idle state). The Toggle Run key must not be held down
- **Run**, when the player moves the character while not facing a wall (moving while facing a wall will maintain the character in the Idle state). The Toggle Run key must be held down
- **Crouch**, when the Crouch key is held down
- **Fall**, when the character leaves ground (for example, if the ground crumbles beneath the character's feet while standing still)
- **Jump**, when the Jump key is pressed
- **Slide**, when the Slide key is pressed

## Walk
Triggers the Walking animation, and applies a horizontal velocity to the character. When playing with a controller, the movement speed is determined by how far you move the analog stick. Moving the analog left/right will linearly speed up Hestmor, until the maximum speed is reached. Can transition to the following states:
- **Idle**, if the player let go of the movement key, or if they try moving towards a wall
- **Jump**, is the Jump key is pressed
- **Crouch**, if the Crouch key is held down
- **Fall**, if the character leaves the ground while moving (walking off of a platform, for example)
- **Run**, if the Toggle Run key is held down while moving

> - **Speed**: 100 📤

## Run
Triggers the Running animation, and applies a horizontal velocity to the character. When playing with a controller, the movement speed is determined by how far you move the analog stick. Moving the analog left/right will linearly speed up Hestmor, until the maximum speed is reached. Can transition to the following states:
- **Idle**, if the player let go of the movement key, or if they try moving towards a wall
- **Jump**, is the Jump key is pressed
- **Slide**, if the Crouch key is pressed
- **Fall**, if the character leaves the ground while moving (walking off of a platform, for example)
- **Walk**, if the Toggle Run key is not being held down while moving

> **Speed**: 200 📤

## Crouch
Triggers the Crouch animation, reducing the character's Main HitBox size (the HitBox used to determine collision against the world). In the future, will also the character's HurtBox size (the HitBox used to detect attacks that hit the character). While Crouching, the character cannot move. After a short delay, the camera will pan down to show what's beneath the character, and will remain lowered until the Crouch key is released. When this happens, the camera will return to it's original position, ending the State on arrival. Can transition to the following states:
- **Idle**, if the Crouch key is released. The transition will only happen when the camera reaches it's original position

> - **Transition**: 0.4 s to crouch/un-crouch. Other actions are blocked during this time
> - **Camera Movement Start Delay**: 0.5 s 📤
> - **Camera Ending Position**: 75 units below Hestmor
> - **Movement Duration**: 0.5 s 📤
> - **Return Duration**: 0.2 s

## Slide
Triggers the Slide animation. For now, no changes are applied to the character's HitBox, but this will change in the future. When the slide ends, the character's horizontal speed will be reduced by 50% while the Standing Up animation plays. When the slide begins, the length of the snap of the CharacterBody2D used by the character is increased, so that the character can slide down slopes without leaving ground. When the slide ends, the snap length is returned to it's previous state. Also when sliding, the character will be faster when going down a slope. Going up a slope when sliding reduces the character's horizontal speed, but maybe it should be blocked. Can transition to the following states:
- **Idle**, after sliding for the full duration of the state (0.5 second by default), or by pressing the Up key during the slide. 
- **Jump**, by pressing the Jump key while sliding

> - **Speed**: 220 📤
> - **Duration**: 0.5 s 📤
> - **Transition**: 0.3 s to stand up (other actions are blocked during this time)

> **Note**
> Maybe transition to the Fall state if the player slides off of a platform? For now, the slide continues as normal

## Jump
Triggers the animation of the character leaving ground. On enter, the character's horizontal speed is set to 0 as the animation plays. When the animation ends (and thus the character finished the "crouching a little to gain more power" animation), the second part of the animation plays, and the character's horizontal speed is returned to it's previous value. The character cannot be moved during the jump, so jumping while standing still will result in a purely vertical jump. Jumping while moving will result in a jump forwards. Can transition to the following states:
- **Fall**, if the character's vertical speed increases above 0 (meaning the character is no longer rising from the jump, but falling after reaching it's peak)
- **Idle**, if the character hits the ground while ascending (for example, by jumping towards a slope)
- **Grab Ledge**, if the character touches a ledge. A ledge is a wall that does not reach the full height of the character

> - **Speed**: -400 📤
> ⏹ The Ledge Grabbing mechanic still needs some work

## Fall
Triggers the animation of the character falling. If the character reaches the ground, the landing animation will play, and only after it is finished the character will transition to the next state. Can transition to the following states:
- **Idle**, if the character touches the ground
- **Grab Ledge**, if the character touches a ledge. A ledge is a wall that does not reach the full height of the character

> Default Transition: 0.1 s to recover from landing (other actions are blocked during this time)
> ⏹ The Ledge Grabbing mechanic still needs some work

## Grab Ledge
No animations exists for this state yet, and the implementation is very rough. The idea is the following:
- During a jump, if the player touches a wall, two RayCasts will be used to determine the height of the wall.
- If the wall is smaller than the character's waist, a Vaulting animation will play and the character will move to the ground above, near the edge of the platform, transitioning to the Idle state
- If the wall if taller than the character's waist, but smaller than the character's height, a Grabbing Ledge animation will play, and the character will hang from the ledge. Pressing the Down key will make the character let go of the ledge, dropping to the ground below. Pressing the Jump key will trigger a Climb Ledge animation, and move the character to the ground above, near the edge of the ledge, transitioning to the Idle state

> ⏹ Things we need to discuss:
> - Is this implementation good enough?
> - What keys will be used to change states?
> - Will the player be able to attack while hanging?
> - From which height will the character hang?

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