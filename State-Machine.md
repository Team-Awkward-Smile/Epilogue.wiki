The State Machine of Hestmor currently looks like this:

``` mermaid
stateDiagram-v2
    state special: Special { 
       any_state: Any State
       any_state --> TakeDamage
       any_state --> Die
    }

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
    Idle --> Slide
    Walk --> Crouch
    Walk --> Jump
    Walk --> Fall
    Walk --> Melee_Attack
    Walk --> Run
    Walk --> Idle
    Walk --> Crawl
    Walk --> Slide
    Run --> Slide
    Run --> Jump
    Run --> Fall
    Run --> Idle
    Run --> Walk
    Run --> Melee_Attack
    Run --> Crawl
    Crouch --> Idle
    Jump --> Idle
    Jump --> Fall
    Jump --> Grab_Ledge
    Jump --> Vault
    Fall --> Idle
    Fall --> Grab_Ledge
    Fall --> Vault
    Slide --> Idle
    Slide --> Jump
    Grab_Ledge --> Fall
    Melee_Attack --> Idle
    LookUp --> Idle
    Growl --> Idle
    Vault --> Idle
    Crawl --> Idle
```

Here's a more in-depth explanation of each State. Properties tagged with a 📤 are editable from the Editor, allowing their values to be changed without changing the code.

## Idle
The main state. Will trigger the Idle animation on enter. Can transition to the following states:
- **Walk**, when the player moves the character while not facing a wall (moving while facing a wall will maintain the character in the Idle state). The Running condition must not be met
- **Run**, when the player moves the character while not facing a wall (moving while facing a wall will maintain the character in the Idle state). The Running condition must be met
- **Crouch**, when the Crouch key is held down
- **Fall**, when the character leaves ground (for example, if the ground crumbles beneath the character's feet while standing still)
- **Jump (Vertical)**, when the Jump key is pressed
- **Slide (Front Roll)**, when the Slide key is pressed
- **Growl**, when the Growl key is pressed
- **Vault**, when the Jump key is pressed near a wall that does not reach Hestmor's height
- **Attack (Swipe)**, when the Attack key is pressed without a gun equipped

> **Running Condition**: when playing on a controller with the Retro Control Scheme, pressing Select will toggle between Walking and Running. In all other cases, the Run Modifier key must be held

## Walk
Triggers the Walking animation, and applies a horizontal velocity to the character. When playing with a controller, the movement speed is determined by how far you move the analog stick. Moving the analog left/right will linearly speed up Hestmor, until the maximum speed is reached. If the player walks backwards (i.e. in the direction opposite to the direction Hestmor is facing), the walking speed will be reduced by 50%. Can transition to the following states:
- **Idle**, if the player let go of the movement key, or if they try moving towards a wall
- **Jump (Low)**, is the Jump key is pressed
- **Crouch**, if the Crouch key is held down
- **Fall**, if the character leaves the ground while moving (walking off of a platform, for example)
- **Run**, if the Running Condition is met while moving
- **Crawl**, if walking over a slope steeper than 40º
- **Attack (Uppercut)**, when the Attack key is pressed without a gun equipped
- **Slide (Knee Slide)**, when the Slide key is pressed

> - **Speed**: 100 📤

> **Running Condition**: when playing on a controller with the Retro Control Scheme, pressing Select will toggle between Walking and Running. In all other cases, the Run Modifier key must be held

## Run
Triggers the Running animation, and applies a horizontal velocity to the character. When playing with a controller, the movement speed is determined by how far you move the analog stick. Moving the analog left/right will linearly speed up Hestmor, until the maximum speed is reached. If the player runs backwards (i.e. in the direction opposite to the direction Hestmor is facing), the running speed will be reduced by 50%. Can transition to the following states:
- **Idle**, if the player let go of the movement key, or if they try moving towards a wall
- **Jump (Long)**, is the Jump key is pressed
- **Slide (Long)**, if the Crouch key is pressed
- **Fall**, if the character leaves the ground while moving (walking off of a platform, for example)
- **Walk**, if the Running Condition is not met while moving
- **Crawl**, if running over a slope steeper than 40º
- **Attack (Slide)**, when the Attack key is pressed without a gun equipped

> **Speed**: 200 📤

> **Running Condition**: when playing on a controller with the Retro Control Scheme, pressing Select will toggle between Walking and Running. In all other cases, the Run Modifier key must be held

## Crouch
Triggers the Crouch animation, reducing the character's Main HitBox size (the HitBox used to determine collision against the world). In the future, will also the character's HurtBox size (the HitBox used to detect attacks that hit the character). While Crouching, the character cannot move. Can transition to the following states:
- **Idle**, if the Crouch key is released. The transition will only happen when the Standing Up animation finishes playing

> - **Transition**: 0.4 s to crouch/un-crouch. Other actions are blocked during this time

## Slide
Triggers the Slide animation. For now, no changes are applied to the character's HitBox, but this will change in the future. When the slide ends, the character's horizontal speed will be reduced by 50% while the Standing Up animation plays. When the slide starts, the value of `FloorMaxAngle` of the character will be set to 0, meaning it cannot go up slopes, and will move faster when going down slopes. After the slide ends, the value of `FloorMaxAngle` will be set to 45, returning the slope interaction to it's default. The speed of the slide is determined based on Hestmor's previous State, according to the following table:

Previous State | Slide Type | Slide Speed
-------------- | ---------- | -----------
Idle           | Front Roll | 100 (default)
Walk           | Knee Slide | 160 (default)
Run            | Long Slide | 220 (default)

If the Attack State was triggered while running, Hestmor will transition to this State instead, and a damaging HitBox will be spawned for the duration of the slide. Can transition to the following states:
- **Idle**, after sliding for the full duration of the state (0.5 second by default), or by pressing the Up key during the slide. 
- **Jump (Long)**, by pressing the Jump key while sliding

> - **Speed (Long)**: 220 📤
> - **Speed (Knee)**: 160 📤
> - **Speed (Front Roll)**: 100 📤
> - **Duration**: 0.5 s 📤
> - **Transition**: 0.3 s to stand up (other actions are blocked during this time)

> **Note**
> Maybe transition to the Fall state if the player slides off of a platform? For now, the slide continues as normal

## Jump
Triggers the animation of the character leaving ground. On enter, the character's horizontal speed is set to 0 as the animation plays. When the animation ends (and thus the character finished the "crouching a little to gain more power" animation), the second part of the animation plays, and the character's horizontal speed will be set to a value according to it's facing position and jump type, according to the following table:

Previous State | Jump Type     | Horizontal Speed
---------------| ------------- | -----------------
Idle           | Vertical Jump | 0
Walk           | Low Jump      | 80 (default)
Run            | Long Jump     | 160 (default)
Slide          | Long Jump     | 160 (default)

The type of jump determines the horizontal speed used. All 3 types use the same vertical speed. Can transition to the following states:
- **Fall**, if the character's vertical speed increases above 0 (meaning the character is no longer rising from the jump, but falling after reaching it's peak)
- **Idle**, if the character hits the ground while ascending (for example, by jumping towards a slope)
- **Grab Ledge**, if the player touches a ledge that's between 0 and 30 pixels below Hestmor's head
- **Vault**, if the player touches a ledge that's more than 30 pixels below Hestmor's head

> - **Vertical Speed**: -400 📤
> - **Horizontal Speed (Low Jump)**: 80 📤
> - **Horizontal Speed (Long Jump)**: 160 📤

## Fall
Triggers the animation of the character falling. If the character reaches the ground, the landing animation will play, and only after it is finished the character will transition to the next state. Can transition to the following states:
- **Idle**, if the character touches the ground
- **Grab Ledge**, if the player touches a ledge that's between 0 and 30 pixels below Hestmor's head
- **Vault**, if the player touches a ledge that's more than 30 pixels below Hestmor's head

> Default Transition: 0.1 s to recover from landing (other actions are blocked during this time)

## Grab Ledge
On enter, Hestmor will stop moving both horizontally and vertically, and the Grabbing Ledge animation will play. If this animation finishes and no input is detected, the Looking animation will start playing. If at any time the Jump key is pressed, the Climbing animation will play, and after it is finished, Hestmor will be moved up the ledge. The implementation is still rough. Can transition to:

- **Idle**, after the Jump key is pressed and Hestmor finishes climbing
- **Fall**, if the Down key is pressed while hanging

## Melee Attack
Will trigger the Melee Attack animation, which controls the attack HitBox and duration. Can transition to:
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

Each animation has a specific point in which a circular `Area2D` will be created at Hestmor's position. The radius of this area depends on growl type, and each value can be set from the Editor. The area will remain active until the animation finishes, at which point it will be destroyed. Every enemy inside the area will be affected by the growl, depending on how far away they are from Hestmor, and on cover. Each type of Growl (Weak, Medium, and Strong) is defined by a custom object, and each of it's properties can be set from the Editor. Those are:

``` c#
float Strength // The base Strength of the Growl
float StrengthFallOff // How much the Strength is affected by distance. Higher values decrease the distance penalty
float AreaRadius // The radius of the circular area created by the Growl
float MinimumDistance // Enemies that are closer than this value suffer the full effect of the Growl, with no distance penalty
```

The formula for calculating the Strength of the Growl applied to a particular enemy is: $Strength - ({Distance * 0.2} / FallOff) - Penalty$

Where:
- Strength is the base Strength of the Growl performed
- Distance is the distance (in units) from the target to Hestmor (enemies closer than the Growl's `MinimumDistance` have this value set to 0)
- FallOff is the value of `StrengthFallOff` from the Growl performed
- Penalty is either 0 (if the enemy is not blocked by cover) or 200 (if the enemy is behind cover, but still close enough to be affected by the Growl)

Can transition to:

- **Idle**, after the animation finishes

## Vault
Vaults over an obstacle directly in front of Hestmor by playing the Vault animation and snapping Hestmor to a point above the obstacle when the animation finishes. Can transition to:

- **Idle**, after the animation finishes

> - **Duration**: 0.5 s (other actions cannot be performed during this time)

## Take Damage
This special State is mostly used to manage the animation aspect of taking damage, since most of the logic is tied to the `Player` class. If Hestmor takes damage and her HP is still above 0, she will enter this State automatically. The Take Damage animation will play, and Hestmor's Sprite will flash white for a few seconds, during which her HurtBox will be disabled, making her immune to damage caused by other HitBoxes (but not special damage, like falling off a pit, for example). After the defined amount of time passes, her Sprite will return to normal and her HurtBox will be re-enabled. Can transition to:

- **Idle**, after the Take Damage animation finishes (the Sprite blinking and invulnerability is not tied to this State and will remain active for the defined time)

> - **Duration**: 0.2 s
> - **Invulnerability Duration**: 1 s

## Die
This special State is entered automatically if Hestmor's HP drops below 0 after taking damage. Cannot transition to any other State, and will trigger the Event `PlayerDied` after a few seconds, prompting the game to reload the current scene and apply any necessary changes to it.

> - **Duration**: 0.5 s
> - **Event Trigger Delay**: 2 seconds after the Die animation finishes

## Crawl
On enter, the Crawling animation will begin playing. If the movement input is released, the animation will be paused until inputs are received again. For now, the movement speed is constant and Hestmor cannot jump or perform any other actions besides moving horizontally while Crawling. Can transition to:

- **Idle**, if Hestmor moves to flat ground or to a slope between 1 and 39º

> - **Crawling Speed**: 50 📤
> - **Start/End Crawl Delay**: instant (there are no transitions between States, Hestmor will snap to the new animation)