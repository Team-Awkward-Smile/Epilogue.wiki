To make it easier to change how different NPCs act during gameplay, a few properties were made editable from within the Editor. Changing their values will change how the respective NPC will behave, without having to edit the code itself. Following the principles of hierarchy, every NPC in the game uses it's own unique class, but share a few similarities with every other NPC. This hierarchy works like this:

```mermaid
graph LR
Actor-->Npc
Actor-->Player
Npc-->Rob
Npc-->Icarasia
Npc-->etc.
```

This means that every NPC is unique, but they all share the same base class (NPC), as well as the base class Actor. This class is also used by Hestmor, so she also has a few similarities to NPCs

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/49737868/68f6be02-a111-485a-bf21-b9ee55be35f9)

When selecting an NPC, the properties that can be edited will be displayed to the right of the Editor, sorted by the class they belong to. In the above example, you can see properties from the Actor class, the Npc class, and the Icarasia class. Every NPC will have the same Actor and Npc properties, but the properties available to each one in their unique class only belongs to them.

## Actor
The base class shared by all Actors of the game (i.e. Hestmor and NPCs).
| Property | Type | Description |
| -------- | ---- | ----------- |
| Max Health | `float` | Indicates the max HP of this Actor. Higher values means this Actor takes longer to die from damage |
| Current Health | `float` | The current HP of this Actor. Changing this value will change the HP of the Actor when it spawns (for example, to spawn an NPC that's already damaged). When this value drops to 0, the Actor will die

## Npc
Base class shared by all NPCs.
| Property | Type | Description |
| -------- | ---- | ----------- |
| Vulnerability Duration | `float` | The amount of time (in seconds) this NPC will stay Vulnerable. When the time is over, the NPC will recover and be able to act again |

## Icarasia
| Property | Type | Description |
| -------- | ---- | ----------- |
| Preferred Attack | `enum` | The preferred way this Icarasia will attack Hestmor. THIS VALUE CAN BE EDITED AUTOMATICALLY DURING THE GAME. Setting this value manually will alter how this Icarasia will act one Hestmor is detected |
| Detection Distance | `float` | The distance used to check whether Hestmor was detected or not. While Hestmor is farther than this distance, the Icarasia will remain Idle. One Hestmor gets close enough to be detected, the Icarasia will start acting and Hestmor cannot become undetected again |
| Near Terra Bichem | `bool` | If this property is `true`, this Icarasia will fly in small circles without getting too far away from it's original position. If `false`, it will wander around horizontally. This is meant to simulate the behavior of an Icarasia searching for Terra Bischem (`false`), or staying near it after one is found (`true`). Please note that there's no AI involved in the search, so if an Icarasia is placed next to a Terra Bichem while this property is `false`, the Icarasia will act as if no Terra Bischem is nearby |

## Vafa'Keleth
| Property | Type | Description |
| -------- | ---- | ----------- |
| Slide When Shot | `bool` | Determines if this Vafa'Keleth will attempt to slide when shot by the player. If `true`, the property below will be checked before attempting a slide. If `false`, a slide will never be attempted. |
| Slide Percentage Chance | `float` | If `Slide When Shot` is `true`, this property will determine how likely a slide will be performed when this Vafa'Keleth is shot. This value can range from 0 (0% chance) to 1 (100% chance). Default value = 0.3 (30% chance) |