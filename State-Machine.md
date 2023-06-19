The State Machine of Hestmor currently looks like this:

``` mermaid
graph TD;
    A[Idle] --> B[Walk]
    A[Idle] --> J[Run]
    A[Idle] --> C[Crouch]
    A[Idle] --> D[Jump]
    A[Idle] --> E[Fall]
    A[Idle] --> I[Melee Attack]
    B[Walk] --> C[Crouch]
    B[Walk] --> D[Jump]
    B[Walk] --> E[Fall]
    B[Walk] --> I[Melee Attack]
    B[Walk] --> J[Run]
    J[Run] --> F[Slide]
    J[Run] --> D[Jump]
    J[Run] --> E[Fall]
    J[Run] --> A[Idle]
    J[Run] --> B[Walk]
    J[Run] --> I[Melee Attack]
    C[Crouch] --> A[Idle]
    D[Jump] --> A[Idle]
    D[Jump] --> E[Fall]
    D[Jump] --> G[Grab Ledge]
    E[Fall] --> A[Idle]
    E[Fall] --> G[Grab Ledge]
    F[Slide] --> A[Idle]
    F[Slide] --> D[Jump]
    G[Grab Ledge] --> E[Fall]
    G[Grab Ledge] --> H[Climb Ledge]
    H[Climb Ledge] --> A[Idle]
```

Here's a more in-depth explanation of each State:

## Idle
The main state. Will trigger the Idle animation on enter. Can transition to the following states:
- **Walk**, when the player moves the character while not facing a wall (moving while facing a wall will maintain the character in the Idle state). The Toggle Walk key must be held down, or the joystick's value must be lower than half of it's full value
- **Run**, when the player moves the character while not facing a wall (moving while facing a wall will maintain the character in the Idle state). The Toggle Walk key must not be held down, or the joystick's value must be higher than half of it's full value
- **Crouch**, when the Crouch key is held down
- **Fall**, when the character leaves ground (for example, if the ground crumbles beneath the character's feet while standing still)
- **Jump**, when the Jump key is pressed

## Walk
Triggers the Walking animation, and applies a horizontal velocity to the character. Can transition to the following states:
- **Idle**, if the player let go of the movement key, or if they try moving towards a wall
- **Jump**, is the Jump key is pressed
- **Crouch**, if the Crouch key is held down
- **Fall**, if the character leaves the ground while moving (walking off of a platform, for example)
- **Run**, if the Toggle Walk key is not held down while moving, or the joystick's value if higher than half of it's full value

## Run
Triggers the Running animation, and applies a horizontal velocity to the character. Can transition to the following states:
- **Idle**, if the player let go of the movement key, or if they try moving towards a wall
- **Jump**, is the Jump key is pressed
- **Slide**, if the Crouch key is pressed
- **Fall**, if the character leaves the ground while moving (walking off of a platform, for example)
- **Walk**, if the Toggle Walk key is being held down while moving, or the joystick's value if lower than half of it's full value

## Crouch
Triggers the Crouch animation, reducing the character's Main HitBox size (the HitBox used to determine collision against the world). In the future, will also the character's HurtBox size (the HitBox used to detect attacks that hit the character). While Crouching, the character cannot move. Can transition to the following states:
- **Idle**, if the Crouch key is released

## Slide
Triggers the Slide animation. For now, no changes are applied to the character's HitBox, but this will change in the future. Can only be performed by pressing the Crouch key while running. When the slide begins, the character gains a bonus to it's horizontal speed (10%, by default). When the slide ends, the character's horizontal speed will be reduced by 50% while the Standing Up animation plays. When the slide begins, the length of the snap of the CharacterBody2D used by the character is increased, so that the character can slide down slopes without leaving ground. When the slide ends, the snap length is returned to it's previous state. Can transition to the following states:
- **Idle**, after sliding for the full duration of the state (0.5 second by default), or by pressing the Up key during the slide. 
- **Jump**, by pressing the Jump key while sliding

> **Note**
> Maybe transition to the Fall state if the player slides off of a platform? For now, the slide continues as normal

## Jump
Triggers the animation of the character leaving ground. On enter, the character's horizontal speed is set to 0 as the animation plays. When the animation ends (and thus the character finished the "crouching a little to gain more power" animation), the second part of the animation plays, and the character's horizontal speed is returned to it's previous value. The character cannot be moved during the jump, so jumping while standing still will result in a purely vertical jump. Jumping while moving will result in a jump forwards. Can transition to the following states:
- **Fall**, if the character's vertical speed increases above 0 (meaning the character is no longer rising from the jump, but falling after reaching it's peak)
- **Idle**, if the character hits the ground while ascending (for example, by jumping towards a slope)
- **Grab Ledge**, if the character touches a ledge. A ledge is a wall that does not reach the full height of the character

> ⏹ The Ledge Grabbing mechanic still needs some work

## Fall
Triggers the animation of the character falling. If the character reaches the ground, the landing animation will play, and only after it is finished the character will transition to the next state. Can transition to the following states:
- **Idle**, if the character touches the ground
- **Grab Ledge**, if the character touches a ledge. A ledge is a wall that does not reach the full height of the character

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