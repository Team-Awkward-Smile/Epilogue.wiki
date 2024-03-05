## Name [required]
### Idle [required]
Behaviors in this category will be used while the enemy is present in the world but hasn't detected Hestmor yet. The condition used to "detect" can be unique to each enemy (distance from Hestmor, triggered events, etc.).

### Combat [required]
Behaviors in this category will be used when the enemy engages Hestmor in combat. This can include things like the way attacks are performed, the rough distance, the direction of the attacks, etc.

### Growl [required]
This section defines what happens when the enemy is affected by Hestmor's Growl. Each behavior can be defined to trigger when a specific type of Growl affects the enemy.

### Taking Damage [optional]
This section is for behaviors used when the enemy takes damage. Each behavior can also be used for a specific situation, like taking a certain type/amount of damage, being damaged by the player or by another enemy, etc.

### Vulnerability [optional]
If a specific behavior is supposed to be triggered when the enemy becomes Vulnerable, it should be defined in this section. If this section is omitted, the default logic will be used (enemy becomes stunned for a few seconds while blinking, and it becomes open to Executions).

### Desperation [optional]
If the enemy acquires new behaviors after recovering from the Vulnerability, they should be defined here. If this section is omitted, the enemy will continue to act normally after recovering.

### Dying [optional]
If required, this section can be used for behaviors triggered when the enemy dies. If the enemy is supposed to simply die and de-spawn, this section can be omitted.

### After Player Dies [optional]
If required, this section can be used for behaviors triggered when the player dies. If this section is omitted, the enemy will return to it's Idle behavior after the player dies

### Execution [optional]
If a specific behavior is meant to be triggered when the enemy is executed, it can be defined in this section. If this section is omitted, executing the enemy will trigger the default logic (spawning the specific gun and equipping it to Hestmor, setting the ammo count depending on the Execution type, playing the death animation, etc.)

### When Shot (optional)
When a gun is fired, the first enemy in it's path (if any) will be notified of the incoming projectile. If a specific behavior should be triggered when the player shoots an enemy, but before the enemy is actually hit, they should be defined here. If this section is omitted, the default behavior will be used, and nothing will happen while the projectile travels towards the NPC.

### Specific Behaviors [optional]
If the enemy has a behavior triggered by something else not listed here, this section can bu used to define them. For example, the Yo-yo Terra Bischem cackles if it manages to hit Hestmor, but since there's no "After Damaging Player" section, that behavior can be defined here (or in the Combat section, if you prefer). If this section is omitted, only the previous triggers will be used to control the behaviors.

***

# Example

## Icarasia
### Idle
If near a Terra Bischem, the Icarasia will fly around the Terra Bischem. Otherwise, it will fly left and right. In both cases, when Hestmor gets too close the Icarasia will engage her.

### Combat
After noticing Hestmor, the Icarasia will fire a projectile if too far from the ground. If not, or if Hestmor gets too close, the Icarasia will perform a sting attack. This attack can target a point in front and below the Icarasia.

### Growl
- Weak Growl: the Icarasia will be unable to move for 1.5 second
- Medium Growl: the Icarasia will flee for 2 seconds
- Strong Growl: the Icarasia will flee for 3 seconds and avoid it's previous position for the same duration

### Taking Damage
After taking damage, the Icarasia will be pushed back a little bit while blinking. If the damage came from a melee attack, the push-back will be increased.

### Desperation
After recovering, the Icarasia will charge at Hestmor like the fly enemy from Rayman (1995)

> Since the other sections (Execution, Player Taking Damage, Dying, etc.) were not included, the regular logic will be used when necessary