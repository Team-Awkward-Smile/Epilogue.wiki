# Stage 1 Enemies 

## Regular Enemies

<details>
<summary>Icarasia</summary>

[icarasia-ai-1.2.pdf](https://github.com/Team-Awkward-Smile/Epilogue/files/13834831/icarasia-ai-1.2.pdf)

- [x] If their position is assigned to a higher position (i.e, near the ceiling) and Hestmor is not in line of sight, Icarasia can be seen flying near the ceiling to check for any Terra Bischems nearby. 

- [x] If a Terra Bischem is nearby, Icarasia can be seen flying around them. (Note: we don't need to do this dynamically, just place the flying sprite near a Terra Bischem from time to time, depending on the stage.)

- [x] When assigned to a lower platform or ground and Hestmor is not in line of sight, they would be flying left and right in wait for Hestmor.

- [x] When noticing Hestmor from a higher or middle place, they will first fire a mud ball at her. 

- [ ] If Hestmor is able to dodge the mudball (projectile in relation to them being at a higher place) and damage them even a single bit, they will flutter downwards to her and attempt mudball again while they do so. Clarification: as they flutter down, they will keep shooting projectiles at her until, they are on the same plane or same level of axis as her. Think of it in way of this. Hestmor is at (0,0) graph scale of a x and y graph. The Icarasia was at (5,5) per se, and upon getting hit, it is making its way back to (0,0) where Hestmor stands. While it does and traveses from (5,5) to (0,0), it will keep throwing projectiles as it flutters down from (5,5), to (4,4), to (3,3), to (2,2), to (1,1), to (0,0). Of course the trajectory is not as straight as that, but I think you get the point. 
 
- [x] When noticing Hestmor from lower ground, they will fly near her and try to sting her with their sting. The point of attack would be the chest. 

- [x] When in close proximity, Icarasia will try to stab Hestmor on her head (by bringing the sting downwards) instead of her heart.

- [x] When shot by Hestmor, Icarasia will remain at its position but would blink with i-frames signifying damage. 

- [x] When melee by Hestmor, Icarasia will be pushed back a little bit. 

- [x] Obvious to mention, but the two glory kill animations. Clarification: The two glory kill animations, slow kill and fast kill. Slow kill yields more ammo, while fast kill yields less ammo. The amount of ammo to be extracted from each of them will be given in the excel sheet, but yeah, you can experiment with random values for now.  

- [x] Growl Mechanics In Relation To Icarasia (timing subjective to change in relation to the testing):
  - [x] Weak Growl: The Growl at full health or 3 HP or higher, the lower growl, **makes Icarasia stop at its position for 1.5 seconds.**
  - [x] Medium Growl: The Growl at 2 HP, the medium growl, **makes Icarasia slowly backs away from its position for 2 seconds.**
  - [x] Strong Growl: The Growl at 1 HP, the high growl, **makes Icarasia run away immediately and not return to its previous position for 3 or 3.2 seconds.**
   
- [x] Damage Taken (Hypothetical): 
  - [x] Normal Gun Attack (No Death): Will be unable to move for 0.2 seconds and is pushed back a little. Blinks for very brief second. Damage amount in conjunction to guns to be defined in the excel sheet. But you are free to use hypothetical damage values for now.
  - [x] Empty Gun Thrown (No Death): 2x multiplier to normal gun attack when it is equipped. Blinks for the same amount of time.
  - [x] Normal Melee Attack (No Death): Will be unable to move for 0.4 seconds, and is pushed back a little farther away as in comparison to gun attack. Damage amount in conjunction to melee to be defined in the excel sheet. But you are free to use hypothetical damage values for now. 
  - [x] Melee Damage During Growl Periods: They work on multipliers to normal melee attack. 
        
       - [x] Weak Growl: Stun and other effects are defined above already (check for bold letter above), timing to be determined so it doesn't become broken. During a weak growl state, any melee attack may do 1.2-1.5x multipler of damage. If taken damage during this period, stay stunned.
        
       - [x] Medium Growl: Possible 1.5-1.8x multiplier of damage. If taken damage during this period, speed of retreat slightly increased. 
        
       - [x] Strong Growl: 2-2.5x multiplier of damage. If taken damage during this period, stay stun at place.    
  
 - [x] Glory Kill State: Hypothetically, let's say if health is below 25%. Will blink for 3-4 seconds and be unable to move. Cue stun animation. If either slow or fast glory kill not performed then: 
        
      - [x] A) Blink Continues and the Icarasia tries to kill Hestmor by fluttering slightly up from the ground and attempt a charge/Kamikaze attack like that fly from Rayman (1995). 
       
      - [x] B) If Damaged with guns during glory state kill, cue normal death animation.  
      
      - [x] C) If damaged with melee after failing to do a glory kill after the first time:

      - [x] C.1) cue normal death animation if shot with gun. 
 
      - [x] C.2) Cue execution choices if melee.  

 - [x] Health Depletion (Hypothetical): 
       
    - [x] Death by Gunshot: Immediately cue normal death animation. 
       
       
    - [x] Death by Melee: Glory state is activated, so three possible cues: 
            
             
       - [x] Death by Slow Glory kill: If under its stun state, say hypothetical 3-4 seconds, another melee is performed, and slow glory kill is performed, then cue slow glory kill animation. More ammo is achieved upon gun extraction. Value to be specified, but currently, testing values are allowed. Cue disintegration or depletion animation, sprite cannot be harmed as the dead npc disintegrate. 
             
             
       - [x] Death by Fast Glory Kill: If under its stun state, say hypothetical 3-4 seconds, another melee is performed, and slow glory kill is performed, then cue fast glory kill animation. Less ammo is achieved upon gun extraction. Value to be specified, but currently, testing values are allowed. Cue disintegration or depletion animation, sprite cannot be harmed as the dead npc disintegrate.  
            
             
       - [x] Death if Glory Kill not performed: 

         - [x] Cue normal death animation if gun. 

         - [x] Cue execution if melee. 

#### Icarasia AI Flow Chart 

![Icarasia=ai=flowchart-1 3 drawio](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/ed8a1302-3011-45f4-9c2c-4218bae2ef17)
</details>

<details>
<summary>Vafa' Keleth</summary>

- [x] When Vafa' Keleth doesn't notice Hestmor, they just roam around left and right in search of her. 

- [x] When they notice Hestmor, whether on higher or lower plane, they will first attempt a flame attack. Depending on the either, the flame could go straight from their mouth, or go down like a fountain. 

- [x] When they are damaged, they will attempt to run and get close to Hestmor. 

- [ ] If Hestmor shoots at them while they are running, sometimes they may slide. 

- [x] When they are in close proximity, and I mean very close proximity, that is when they will attempt their melee, i.e., a punch to Hestmor's jaw. 

- [x] Their getting hurt damage is actually opposite to Icarasia. For since they are of more muscular variety: 

  - [x] When shot they will slide back a little. 

  - [x] When melee they won't budge an inch, though the i-frame will still blink and damage will still be done. 

- [ ] The two glory kill animation. 
 
  - [ ] Fast Glory Kill

  - [ ] Slow Glory Kill

- [ ] Growl Mechanics In Relation To Vafa' Keleth (timing subjective to change in relation to the testing):
  - [x] The Growl at full health or 3 HP or higher, the lower growl, Vafa' Keleth stops its attack for 0.6 seconds.
  - [x] The Growl at 2 HP, the medium growl, Vafa' Keleth walks backward while huffing in anger. Said walking backward may last for 1 second. 
  - [ ] The Growl at 1 HP, the high growl, makes Vafa' Keleth walk backwards while huffing in anger for 0.4 or 0.6 second, and then it rushes in anger towards Hestmor to give a similar punch that it attempts to give when Hestmor fails a glory kill animation, but without all the blinking.   
 - [ ] Health Depletion: 
      - [ ] Death by gunshot: Cue normal death animation.
      - [ ] Death by Gunshot: Immediately cue normal death animation. 
       
       
    - [ ] Death by Melee: Glory state is activated, so three possible cues: 
            
             
       - [x] Death by Slow Glory kill: If under its stun state, say hypothetical 3-4 seconds, another melee is performed, and slow glory kill is performed, then cue slow glory kill animation. More ammo is achieved upon gun extraction. Value to be specified, but currently, testing values are allowed. Cue disintegration or depletion animation, sprite cannot be harmed as the dead npc disintegrate. 
             
             
       - [x] Death by Fast Glory Kill: If under its stun state, say hypothetical 3-4 seconds, another melee is performed, and slow glory kill is performed, then cue fast glory kill animation. Less ammo is achieved upon gun extraction. Value to be specified, but currently, testing values are allowed. Cue disintegration or depletion animation, sprite cannot be harmed as the dead npc disintegrate.  
            
             
       - [x] Death if Glory Kill not performed: 

         - [x] Cue normal death animation if gun. 

         - [x] Cue execution if melee. 

- [ ] Damage Taken (Hypothetical): 
  - [ ] Normal Gun Attack (No Death): Will face knockback and slide back a little for 0.3 seconds. Then attempt to get closer to Hestmor. 
  - [ ] Empty Gun Thrown (No Death): 2x multiplier to normal gun attack when it is equipped. Blinks for the same amount of time.
  - [ ] Normal Melee Attack (No Death): Will be unable to move for 0.2 seconds, but will then continue its attack like normal. No knockback. 
  - [ ] Melee Damage During Growl Periods: They work on multipliers to normal melee attack.  

- [x] Glory Kill State: Hypothetically, let's say if health is below 25%. Will blink for 3-4 seconds and be unable to move. Cue stun animation. If either slow or fast glory kill not performed then: 
        
  - [x] Attempt to shoot a large gust of fire at Hestmor on all 8 directions, that is double or triple the fire intensity of its current projectile attack. 
       
</details> 

## Environmental Enemies

Environmental enemies don't have as complex of mechanical work as Regular enemies and they obviously don't possess any glory kill state. Still defining them nonethless.

Note: Growl mechanics have no effects on Environmental enemies as of yet. At least, not one in Stage 1. 

<details>
<summary>Terra Bischem</summary>

[terra-bischem-ai-1.1.pdf](https://github.com/Team-Awkward-Smile/Epilogue/files/14177593/terra-bischem-ai-1.1.pdf)

- [ ] Depending on the area, Terra Bischem can transform into plenty of obstacles: 

  - [x] A Swinging Axe
    - [x] When in swinging axe mode, its eye can only be hurt at a certain height, when it is swinging towards the player's screen, and not away from it. 

  - [x] Rotating Axe 
    - [x] When in rotating axe mode, its eye can only be hurt when the projectile actually hits the eye. Since it would be rotating left and right, the player would need to shoot their shot in advance to hurt it. 

  - [ ] Basically a yo-yo type of ball with its eye. Defined better in the story bible entry, it can basically shoot its eye towards Hestmor like a yoyo. 
    - [x] When Hestmor is first noticed, the animation of its eye fixating on her briefly plays. 
    - [x] When Hestmor is not in sight, animation of its eye looking around is played. 
    - [ ] When in said yo-yo animation, Hestmor can time her attack right, and send the eye back to its socket. If that happens, then the eye blink, signifying damage. 

- [x] When Terra Bischem gets a sucessful shot at Hestmor, hurting her, then its mouth cackling animation would play. 

- [x] It can only be hurt when a melee or projectile is shot at its eye. Any other part of the skin would deflect projectile. 
</details>

<details>
<summary>Moss Plant Of Guwama</summary>
[moss-plant-ai-1.0.pdf](https://github.com/Team-Awkward-Smile/Epilogue/files/14177596/moss-plant-ai-1.0.pdf)
- [x] When Hestmor is not nearby, they look around in fear. 

- [ ] When they notice Hestmor, briefly their eye grow in fear. 

- [x] They only have one attack, the poison ball projectile. 

- [x] When the ball is out and towards Hestmor or bouncing around, they will not attempt a second attack, until that projectile ball is destroyed. 

- [x] They could be killed two ways, either by Hestmor shooting at them directly, as their entire body can be hurt, or throwing the projectile back at them with a well timed melee. 
</details>

# Stage 1 Boss - Euyor 
<details>
<summary>Entry Cutscene</summary>

   - [ ] Euyor suddenly bursts out of the background when the player is going back. 
   - [ ] Euyor grabbing Hestmor and picking it. 
   - [ ] Hestmor bites Euyor and he throws her on the side. 
   - [ ] Rocks fall as platforms. 
   - [ ] Hestmor gets up.
   - [ ] Euyor Roars and boss fight begins. 

</details>
<details>
   <summary>Phase 1</summary>
   <details>
      <summary>Attack 1</summary>

  - [ ] Euyor stomps his feet left and right if player is at medium distance or 
    - [ ] if Euyor is angry after Hestmor getting hit
  - [ ] Euyor stomps his feet left and right until it gets hit or gets a hit. 
  - [ ] If the player gets hit by the stomping attack, then they leave themselves vulnerable to attack 2.

   </details>


<details>
   <summary>Attack 2</summary>

   - [ ] If the player is too close, then Euyor will hit or smash his club down. 
     - [ ] This attack if followed by a stomping attack does twice the damage. 
   - [ ] If the player is standing on the top of the rock, then Euyor will hit his club

</details>
<details>
   <summary>Attack 3</summary>

   - [ ] When player distance is far from Euyor or if it gets 10% of its health drained (at intervals, basically it will only do a throw the first time its health drops below 90%, then when it first time drops below 80% and so on....) Euyor will throw his club as a boomerang. 
   - [ ] Swing 1 (Check diagram for pattern)
   - [ ] Swing 2 (Check diagram for pattern)

</details>

<details>
   <summary>Euyor Damage</summary>

   - [ ] Getting hit in the shin. 
   - [ ] Getting hit in the head.

</details>
<details>
   <summary>Spawn an Icarasia</summary>

   - [ ] Euyor gets a hit on Hestmor. 
   - [ ] Euyor loses 25% of its health.

</details>

- [ ] **Euyor Phase 1 Death Animation**

- [ ] **Euyor Phase 2 Revival Animation**

</details>
<details>
   <summary>Phase 2</summary>

   <details>
   <summary>Attack 1: Yo-yo attack</summary>
   
  - [ ] If the player is at medium distance.
  - [ ] Works as same as Terra Bischem, as Euyor Yo-yos its head towards Hestmor. 
  - [ ] Damage point is either shooting the head or melee it at right time. 

  </details>
  <details>
    <summary>Attack 2: Stomping attack</summary>

    - [ ] If player is too close. 
    - [ ] Works as same as Phase 1. 

  </details>
  <details>
    <summary>Attack 3: Swing attack</summary>

   - [ ] Works on the same logic as Attack 3 of Phase 1, with the percentage chip. 
  - [ ] Swing pattern 1 and 2 are randomized:
  - [ ] Swing pattern 1
  - [ ] Swing pattern 2
  - [ ] Euyor swings and hit his head around.
  - [ ] Only weakpoint is shin. 
  - [ ] If player starts camping on the rock three projectile shots from Attack 4 are sent their way.

  </details>
  <details>
    <summary>Attack 4: Projectile Attack</summary>

  - [ ] One projectile on intervals will pop out of Euyor's fungus and bounce around. 
  - [ ] If the player is camping at rock in case of any of attack 3, they get hit by 3 projectiles instead of 1. 

  </details>
  <details>
    <summary>Spawn Vafa' Keleth</summary>

  - [ ] After every hit Hestmor takes.
  - [ ] Euyor loses 25% of its health. 

  </details>

- [ ] Euyor Second and Final Death animation. 

</details>
<details>
<summary>Euyor Boss Fight diagrams</summary>

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/08311e19-204b-4e91-a1eb-8efe8d745849)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/4eadead6-0b02-42dc-8e2e-350ef26dbee7)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/6b08944f-c90f-4374-a321-f0b2ad573403)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/ff0439a3-d1e7-421e-91b2-6d7de5435e77)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/4148f815-677f-4532-9966-29c14d5fab7b)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/5cfff73c-52d5-471f-8205-eb84396f25d9)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/a1e3a1c7-18ed-4e33-a11f-0d6a03878111)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/8bb627d7-785f-4fe6-a2d6-d1bf7ac062cc)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/b4adebae-44e8-4955-bf9b-c7231aaddcb5)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/8ed9a95a-7c82-4ba1-8ea5-45581391f20f)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/a244f468-8ecf-47da-ad2a-ac3df824d7a8)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/8450351f-c670-45f1-8497-52fb134ebc4c)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/2cf50189-7fbb-4ad0-82ce-b67251f04d94)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/4e55d213-19d9-4c0b-983c-22633d1ae0be)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/860f984d-a8ca-4ab5-9405-2fe8e1c8bf59)

![image](https://github.com/Team-Awkward-Smile/Epilogue/assets/92845232/889c438f-e398-425c-babb-595bd5e8b215)

</details>
</details>


# Stage 2 Enemies 

## Regular Enemies 

<details>
<summary> Tadaki Ei' Tsko </summary>

### Name [required]

Tadaki Ei' Tsko (for easy speaking purposes, you can abbreviate it to TET)
 
### Idle [required]

#### In Water 

 - [ ] If Hestmor is not in detection range, they would be swimming under water, left and right. Their bodies won't be visible, but bubbles can be seen erupting from the water. 

 - [ ] **Detection:** When TET detects Hestmor in water, the bubbles on the water at their position will start bubbling up and they will first jump out of the water and throw a projectile in Hestmor's direction. Then engage in any attempt at either melee or more projectile.

#### On Land 

 - [ ] If Hestmor is not detected, they would be sleeping on the ground. 

 - [ ] **Detection:** When TET detects hestmor on ground, it will wake up, and will directly run to melee Hestmor. While it will perform jump and projectile on ground, though less likely, it will never use that as its first attempt like it does in the water.   

#### Birthing String 

- [ ] On the organic birthing string that can be seen in most of stage 2, they would be hanging from it. Almost lifeless. 

 - [ ] **Detection:** Certain TET on these birthing strings, upon Hestmor detection will start struggling at their place, and drop down to the ground. The rest of combat activities are similar to that of land. 

* **Special Note Of Discussion (For Vitor):** I was thinking of making the TET dropping down from the birthing strings to be on randomizer. Basically which TET falls down to combat Hestmor will be totally random each time the player plays through certain of this section. So basically say the player passes through one of these strings, and it has TET A, TET B, TET C, and TET D, in it, and the first time around, TET B drops in. The player, let's say later dies either with this TET or before a checkpoint from some other enemy, and upon passing through this section they will assume that TET B will drop again, but instead of TET B, TET A drops instead. Then in next run, TET D is the one to drop instead. You know stuff like that where we do a little trolling. A little jest. A little daring-do. Keep the player on the edge. (obviously they will have a visual indicator of TET struggling for a second on their strings first).  

### Combat [required]

#### Melee Attack

- [ ] The creature try to scratch hestmor with its crustacean legs both in water and on land. 

#### Projectile 

##### In Water 

- [ ] In water it will always attempt to jump and throw a spear projectile from its mouth. 

##### On Land 

- [ ] On Land the projectiles would be slower. It will cough it out of its mouth and then throw the projectile in Hestmor's direction. While the jump and projectile is possible on land, that is very unlikely and has a rare chance. (Note: If this rare chance deal is too stupid sounding and unnecessary to code, then we can just make it that TET doesn't jump on land at all.)



### Growl [required]

#### Level 1 Growl

- [ ] In both water and land, the creature would walk backwards a few units before running towards to Hestmor to melee her. 

#### Level 2 Growl

- [ ] In both water and land, would stun at its place for a few seconds out of fear. 

#### Level 3 Growl 

##### In Water 

- [ ] In water the creature would go underwater again, with the bubbles can be seen running away from Hestmor for a good part of few seconds. After the effect is done, they will return to level 2 state where they will be stun for a while, before returning to regular combat. 

##### On Land 

- [ ] On land, they will run away like a bitch. Basically the same behavior as water, but we can actually see them run away screaming for their life. 

### Taking Damage [optional]

#### In Water

- [ ] In water, their sprite will slide a few steps back with either melee or gun attack. Some of the water will splash around. 

#### On Land 

- [ ] On Land, the same thing will happen as water, but no splash will happen for obvious reason. 


### Vulnerability [optional]

- [ ] When vulnerable, the creature will remain standing on its place, with its head spinning dizzily. This is same in both water and land.

### Desperation [optional]

- [ ] The Kamikaze attack in this case is them rushing towards hestmor and giving her a big hug, and attempting to bite off Hestmor's head. Basically they will run and then attempt a grab, and if the player gets into their grab, they will give her a bite. 

- [ ] If Hestmor is on just one health left, then she gets beheaded upon bite.  


### Dying [optional]

#### In Water 

- [ ] While the animation for death is same in both water and land, i.e., they fall down bleeding through their body. In water, they will disappear as their body lowers, and a pool of blood will form at their death spot. 

#### On Land 

- [ ] The body will simply fall to the ground bleeding. Again, same animation. And then disintegrate. We can leave pool of blood on the ground as well if you want. 

### After Player Dies [optional]

- [ ] Nothing special as they just return to idle state. 

### Execution [optional]

#### Fast Glory Kill

- [ ] In fast glory kill Hestmor just puts her hand down the Tadaki Ei' Tsko's throat and pulls out the spear gun. 

#### Slow Glory Kill

- [ ] In slow glory kill Hestmor rips the creature from jaw to stomach, and then take out the spear gun from its body. 


### When Shot (optional)

- [ ] As mentioned in taking damage section, the same thing will happen when melee, in that they will slide back.


### Specific Behaviors [optional]

- [ ] This is not a programmer's thing, more of an artist but just mentioning here, that in the Unantunala boss fight, they will birth themselves by eating out of her body. This is as said an animation thing if anything. 

</details>

## Environmental Enemies

<details>
<summary> Kak-Karau-Hakan </summary>

### Idle [required]

- [ ] The creature will remain still at its position the entire time since it belongs to the environmental enemy variety. It's tongue will stretch all the way to the ground. 

### Combat [required]

- [ ] When Hestmor steps onto its tongue's detection range, the tongue wraps itself around Hestmor's neck and pulls her up. 

- [ ] In case of other hearts, Hestmor will get a small bite and break free.

- [ ] in case of one heart, she will die and her head will be chomped up (i know this is probably more of an animator's thing, but just leaving it here as a reminder in general).  

### Growl [required]
#### Level 1 Growl 
- [ ] In level 1 growl, the enemy will retract its tongue by one unit for 3 seconds. Giving Hestmor a chance to escape its grasp by a long slide. 

#### Level 2 Growl 
- [ ] In level 2 growl, the enemy will retract its tongue by two units for 3 seconds, giving Hestmor a chance to escape its grasp by a medium slide. 

#### Level 3 Growl 

- [ ] In level 3 growl, the enemy will retract its tongue by three units for 3 seconds, allowing Hestmor a chance to escape its grasp by just simply walking past it.   


### Dying [optional]

- [ ] Upon death it will burst and its body parts will fall to the ground. 

### After Player Dies [optional]

- [ ] Munching sound can be heard as its mouth can be seen chewing on the fresh Hestmor skull it has eaten. 


### When Shot (optional)

- [ ] When shot, the creature will close its eyes and retract its tongue. 

### Specific Behaviors [optional]

- [ ] Since this is an venus fly trap equivalent, if an Icarasia is lured to its tongue, the Icarasia will get caught and be eaten. 

- [ ] Since Vafa Keleth is of the same height-weight ratio as Hestmor, it will be able to pick it up, but Vafa Keleth will throw fire at him, and kill him immediately. 

- [ ] In case of other enemies, they would be too heavy for it to lift. So the tongue will lift them a few inches before the enemies drop back to the ground on their own. (we won't even require any animations I believe, just the sprites being lift up; but we can add something special in post production if the artist agrees to it)

</details> 

# Stage 2 Boss - Unantunala 

(Note: will fill this later) 

# Stage 3 Enemies 

## Regular Enemies 

<details>
<summary>Temela Umami Chibara (or short for TUC) </summary>

### Idle [required]
- [ ] When player is not detected, it would be sleeping on the ground OR a water body if its nearby. 

- [ ] They are capable of swimming across water bodies. 

- [ ] Some of them maybe running back and forth, in such case there might be a dead body nearby to suggest a freshly eaten corpse. 

- [ ] **Detection:** When player is detected while it is sleeping, it will first get on its feet and throw projectile at it. 

- [ ] **Detection:** When player is detected while it is running around, it will storm closer to Hestmor to give her a kick (melee). 

### Combat [required]
- [ ] For melee they get closer and give Hestmor a kick. 

- [ ] For projectile, they shoot out their own second head from their ass. 


### Growl [required]

#### Level 1 Growl 

- [ ] Level 1 Growl Makes them angry as if they were at a distance throwing projectile, they will get closer to you and switch the melee. 

- [ ] If they were already at a melee state, then they will give you two successive kicks instead of one. 

#### Level 2 Growl 

- [ ] At level 2 growl, they will get a bit afraid, and take four or five steps back from Hestmor for 2-3 or seconds i guess. During this backing up state, they won't respond to any attacks given and take it like a bitch. 

#### Level 3 Growl 

- [ ] At level 3 growl, they will run away in the opposite direction of Hestmor for good 5 seconds. When they regain composure instead of going near Hestmor, they will stay at whatever position they stopped to. 

- [ ] In case they hit a wall while running away, they will stop running regardless of time. 

- [ ] If they are on a water body though, they will hide inside the water for a few seconds. 

- [ ] If Hestmor gets in their detection range again, combat resumes as normal.  


### Taking Damage [optional]

- [ ] When taken damage by either Melee or shooting, they will remain still at their position. 

- [ ] Upon taking damage, they will experience a stun of few seconds. 


### Vulnerability [optional]

- [ ] When in vulnerability threshold, their entire body sprite would change from that of a creature with endoskeleton to a creature with exoskeleton. (See story bible for more information https://github.com/Team-Awkward-Smile/Epilogue/wiki/Story-Bible#temela-umami-chibara-or-short-for-tuc) 


### Desperation [optional]

- [ ] When in Kamikaze mode, the creature will attempt to headbutt the player. 


### Dying [optional]

- [ ] When dying normally, it will bleed a bit and fall to the floor. 


### After Player Dies [optional]

- [ ] They will T-bag hestmor's corpse. 

### Execution [optional]

#### Fast Glory Kill 

- [ ] In fast kill, Hestmor will directly pull the undeveloped head out of TUC's ass and blood will fall out from the ass if droves when the weapon is removed. 

#### Slow Glory Kill 

- [ ] In slow kill, Hestmor will first tear of its legs, then she will tear apart his butt by splitting it open, that the weapon and the guys of this creature will fall out on the floor. Hestmor will then pick up the weapon automatically.  


#### When Shot (optional)

- [ ] When shot normally, they will slightly bleed, but it won't cause a change in their behavior. 

Specific Behaviors [optional]

- [ ] If they accidentally come in the front of Vafa Keleth when its throwing out fire, then a bit of STEAM will evaporate from it. 

</details>

## Environmental Enemies 

<details> 
<summary> Weeseat Dentacle </summary>

### Idle [required]

- [ ] When idle, it will remain still with its spike parts showing upwards. 

### Combat [required]

- [ ] It has only one attack. If hestmor passes it, then it will slam itself on the ground (in a 2.5 D manner). 

- [ ] If it gets Hestmor at 3 or 2 health, then one health will be removed. 

- [ ] If it kills Hestmor, then its spikes in front can be seen bleeding. 


### Growl [required]

Growls have no effects on Weeseat dentacles. 


### Taking Damage [optional]

- [ ] The only area it can be damage at, is its eye on its back, which is only exposed when it slams itself on the ground. So the player will have to dodge by sliding to expose this eye. 


### Dying [optional]

- [ ] When dead, its eye will burst and a bubbled form of Omega-3 fatty acid will pour out. 

(Note for vitor: should we make this omega-3 fatty acid drinkable to restore health? Since I just realized that a common source of Omega-3 fatty acid is fish, which is beneficiary for cats). 


### After Player Dies [optional]

- [ ] As mentioned in the combat, section, its spikes may bleed. (sorry for the repetition). 


### When Shot (optional)

- [ ] Whether shot or meleed in its eyes, it will show the same behavior as told in *Taking Damage* section. 


### Specific Behaviors [optional]

(May need discussion)

- [ ] This is a super, super, secret easter egg idea referencing this - https://www.youtube.com/watch?v=RkgO8kTcS6g . If the player goes into the audio files and replace the stage music with this audio file https://downloads.khinsider.com/game-soundtracks/album/maniac-mansion/12.%2520Tentacle%2520Mating%2520Call.mp3 , then Weeseat Dentacles will start dancing instead of attacking, with the dialogue, "FUCK YEAH, TENTACLE MATING MUSIC" showing above their head.  



</details>

# Stage 3 Boss - Jovam and Jonan 

Note: will write the mechanical workings of the boss later


# Stage 4

## Regular enemies 
<details>
<summary>Korgo-ahan</summary>

### Idle [required]

- [ ] When Hestmor is not detected they can be seen meditating on the ground with their scythe buried straight up. 

- [ ] **Detection:** Upon Detection they spring up to their feet and grab their scythe. 

- [ ] **Detection:** After they have gotten to their feet though, they will never approach Hestmor themselves, and will spit projectile at her. 

- [ ] **Detection:** Only when Hestmor herself comes near them, do they switch to melee. 

### Combat [required]
- [ ] Melee: For melee they swing their scythe. 
- [ ] (Note: This is more of an animation thing than anything as a reminder) Whenever they swing their scythe, they have trouble pulling its weight and almost falls down sideways in trying to swing it.

- [ ] Projectile: They throw spread bullet from their mouth. Which is similar to this. 

![image](https://github.com/user-attachments/assets/46af44d5-490c-4237-85bb-2e0ccbdc3039)

- [ ] (Note: again, more of an animation thingey) They spit spread bullets from their mouth, and do a gagging motion before throwing that.

### Growl [required]
#### Level 1 Growl 

- [ ] Melee: Level 1 growl will make their scythe swing slower. 

- [ ] Projectile: Level 1 growl will reduce the number of spread patterns thrown out of the mouth. For example of the pattern is of five layers usual. 

![image](https://github.com/user-attachments/assets/02a0947e-057e-414e-9e71-8ffd2f993fb3)

Then it will turn to four or three layers from either bottom or up; allowing Hestmor better area to dodge. 

#### Level 2 Growl 

- [ ] Level 2 growl is what would make them angry, and the only time, if they are at a distance they will come closer to themselves instead of the other usual way around. 

- [ ] If they are already close though, then it will cancel out their next swing of scythe. 

#### Level 3 Growl 

- [ ] A level 3 growl will stun them at their place for a good part of a 6 or so seconds. 





### Taking Damage [optional]

- [ ] When taking damage, they don't move at all because of their heavy weight. 

- [ ] (Currently this is just a suggestion) Perhaps due to their fat body, it is Hestmor that gets bounced back a few steps if she melees them. The korgo-ahan will still be the one to receive the damage, but yeah, thought that might be funny. 

### Vulnerability [optional]

- [ ] Upon reaching vulnerability threshold, their armor will break. 

- [ ] When vulnerable they will roll on the floor in their stun state. 

### Desperation [optional]

- [ ] If they are in Kamikaze mode, they will roll towards Hestmor. Like, they will roll their entire body towards Hestmor, and the crush of it can kill her.

### Dying [optional]
- [ ] Upon normal death, their body will deflate like a balloon as blood will pour out onto the land. If Hestmor slides on this poured blood, she will reach extra distance. 

### After Player Dies [optional]

- [ ] After Hestmor dies, they decapitate her head with their scythe. 

### Execution [optional]
- [ ] When killed in slow glory kill, hestmor will make a slash on their guts, making said guts fall out, and then ripping upwards would take out their entire head for weapon.

- [ ] When killed in fast glory kill, Hestmor will just round-house kick the head out of the skull (upwards) and then will quickly catch the head.

### When Shot (optional)

- [ ] The bullets that hit their skin will do damage, but those that hit their armor might deflect (needs discussion)

### Specific Behaviors [optional]
- [ ] The working of them also works on a chain AI observation. Basically if there are two enemies in the room, and you kill first one by shooting it in the stomach, then the second one would lay down everytime you try to shoot it at the stomach. So you would either have to shoot at head or legs. This might or might not work. So, we can abandon this if possible. But it is not a complete learning process. Basically information given to enemies of one room, won't carry over to enemy of another room. It is basically on the fact, if there are two Korgo-ahans in 100 unit distance from each other, then one can observe how the player kills the first one, and try to avoid the same mistakes. Base word: Try. I do have a flowchart in mind on how that works. But yeah, out of all the things, this idea might get the axe easily if it does work out in the first few rounds of testing, since...it already sounds like a nightmare, even if I think it is pullable since I do have the behaviors in mind. ;o


</details>

## Environmental Enemies 

<details>
<summary> Vicious Ribiscus </summary>

### Idle [required]

- [ ] When Hestmor is not detected, its mouth remain open on the ground. 

- [ ] **Detection:** As soon as Hestmor steps on it, its jaw will snap. 



### Combat [required]

- [ ] It only has one combat move since it is an environmental enemy, and that is if Hestmor steps on it, he will bite. 

- [ ] To get out of its grasp, the player will have to hit the attack button repeatedly or it will drain their entire health. 


### Growl [required]

#### Level 1 

Level 1 growl has no effect on the enemy. 

#### Level 2 

Level 2 growl has no effect on the enemy. 

#### Level 3 

- [ ] In level 3 growl, all the Vicious ribiscus in Hestmor's 100 unit radius will shut their mouth for five-to-eight seconds, allowing her to walk over them. 



### Taking Damage [optional]

- [ ] They cannot be melee. If the player attempts to, they will get their foot trapped. 


Dying [optional]

- [ ] When they die, their jaw opens as their entire body disintegrates. 


When Shot (optional)
 - [ ] When shot, their jaws will snap for two seconds before opening back up. Allowing the player to walk past them. 

Specific Behaviors [optional]

- [ ] (needs discussion) I was thinking if heavier enemies like Korgo-ahan or TUC walk over them, they will die from the pressure of weight put upon them. Same thing goes for Vafa' Keleth, as they may die from their heat. 

- [ ] (needs discussion) The only enemy I was thinking that could get trapped on them were TET, but dunno if making additional animation for it would be worth it. So will put this on a "things we can add in post-production if we have the energy and will" list. 


</details>


# Stage 4 Boss - Kokisho 

Note: Will write this later. 

# Stage 5 Enemies 

## Regular Enemies 

<details>
<summary> Chi-Chairpo </summary>

### Idle [required]

- [ ] When Chi-Chairpo have not detected Hestmor, they could be seen moving their jaws as if chewing something. [More of an animation thingey] Bottom line is they stand still in one place. 

- [ ] If there are two Chi-Chairpo's nearby, they can be seen staring at each other and moving their mouth as if holding a conversation. If there are three then the third one would be ignored in conversation. 

![image](https://github.com/user-attachments/assets/1ba537f4-57c8-4a82-99de-2356a0e98df0)

- [ ] **Detection:** Whenever they spot Hestmor nearby, their first line of attack is the spit attack - regardless of the distance. 


### Combat [required]

- [ ] They spit an acidic goo as a projectile, that forms a puddle on the ground. When hestmor gets hit by it, she at first obviously loses a health, but if she remains standing with the goo beneath her, she will get trapped in it. (Since this follows the logic of the puddle, Hestmor will have to front roll to get out of the puddle before the creatures come near her to melee.) 

- [ ] Projectile pattern is follows spitting logic, so it isn't in a straight line but always locked onto Hestmor's position before they spit it out. (but obviously when the spit is out, hestmor can dodge forward or backward to escape the projectile.) 

![image](https://github.com/user-attachments/assets/5c7561d3-24ae-44f8-9606-8fc2403d2878)
 

- [ ] If Hestmor is trapped in their goo, then they will come near her to melee. The melee is them hitting you with the tentacle.

### Growl [required]

#### Level 1 Growl 

- [ ] A level 1 growl would stun them in their position for 1 or 2 second. 

#### Level 2 Growl 

- [ ] Level 2 growl will make them unable to change position (read specific behavior for further details). Basically if they are standing upside down on the ceiling they will be unable to fall to the ground and if they are on ground, they will be unable to fall back to the ceiling. This effect lasts for a good 10-15 seconds. 

#### Level 3 Growl 

- [ ] On level 3, it will mess with their lock-on on hestmor, and they will miss all of their spit shots for the next 5-10 seconds. Making them unable to hit Hestmor. 
 

### Taking Damage [optional]

- [ ] They will slide a few inches upon being hit, and their mouth will open in agony and SFX of them screaming will play. 


### Vulnerability [optional]

- [ ] When vulnerable and spinning, some of Zagara's parasites can be seen spitting out of their mouth. (Note this is more animation thingey)

### Desperation [optional]

- [ ] When in Kamikaze mode, their entire eye will go red, and they will jump towards Hestmor in an attempt to grab her.

- [ ] If grabbed, they will lift Hestmor by their tentacles, and then do an acid spill on her over and over again, until she is dead. In order to break free Hestmor will have to repeatedly press the attack button.


### Dying [optional]

- [ ] When dead, their goo will spread at their dying spot, creating a temporary puddle for 2-5 seconds before fading away. However, if Hestmor lands on this puddle she won't lose a health, only get stuck that would require a front roll to get out like any puddle. 


### After Player Dies [optional]

- [ ] After player's death, they will hop away from her. Not even bothering to eat her. 

- [ ] In the secret co-op mode, if they manage to kill both BOB and Hestmor, and if two Chi-chairpo are standing nearby, they will take out a can of fanta and cheers with each other. (This is for post production, and animation, and only if we got time or wish to add this. Need discussion regarding that secret co-op mode later.) 


### Execution [optional]

- [ ] In Fast glory kill, Hestmor will simply put her hand in their mouth (we can reuse some animation from Icarasia fast glory kill here) and pull out the acid gun from it. 

- [ ] In Slow Glory Kill, Hestmor will dig both her claws on their upper jaw, and put one leg on their lower jaw and then rip them from up to down. 


### When Shot (optional)

- [ ] If they manage to get shot (read specific behaviors), then in case they were standing up when shot, they will fall down, and if they were standing on the group, they will jump to the ceiling. 

- [ ] If shot by a flamethrower or spread gun, they will remain in their position but **not** be stunned. 

- [ ] If hit by the spear gun (their biggest weakness), then they will go stun on their place for a few minute seconds. 


### Specific Behaviors [optional]

- [ ] They dodge attacks. Yes. If Hestmor shoots at them Horizontally with a gun that is anything but a flamethrower or spread gun, they will jump upward or downwards. In order to defeat them, Hestmor will have to shoot at them diagonally or vertically.

- [ ] Note, they don't simply walk, they hop. Basically they will hop forward instead of walking, so they will always skip a few blocks and stuff while in movement. 


</details>

## Environmental Enemies 

<details>

<summary> Laqua Biramba </summary>

(Note: Think of this creature like a deadly see-saw)

(In case any description here seems confusing, then let me know, and I will try to explain it better with drawings.)

### Idle [required]

- [ ] When Hestmor is not detected, this creature will remain still, with both its balancing board like thorns resting at equal height. 

- [ ] **Detection:** It will tilt in Hestmor's direction to stomp her with one of her thorns.  

### Combat [required]

- [ ] It tilts left and right, hoping to crush Hestmor with his thorns. That's it, that its function as an environmental enemy. 

### Growl [required]

All levels of Growl has no effect on the enemy.


### Taking Damage [optional]

- [ ] When taking damage, maggots pour out of its mouth and eye socket. 

## Dying [optional]

- [ ] When dying, its face will go flat, and all get covered in the maggots that pour out in droves and almost cover its face. [More of an animation thingey.]

### After Player Dies [optional]

- [ ] It will go back to its idle position after player death. 


### When Shot (optional)

- [ ] Same as taking damage. 


### Specific Behaviors [optional]

- [ ] At one point, the player will encounter a Laqua Biramba that is tired and visible ill (more maggots pore out of its eye socket and mouth). The player can make an enemy fall on one of its plank and climb up on the other side of the plank. When the enemy falls, the creature leans heavily on one side, propogating Hestmor up in the air.



</details>

# Stage 5 Boss - Foki-Umia 

Note: will write boss entry later 

# Bonus Level 

## Regular Enemies 

Note: Will write spider-children behavior after discussion. 

# Bonus level boss - Spider-mother 

Note: I am thinking of some meta tricks for her, but will write finalized versions here after group discussion. 

# Stage 6 

Note: will write stage enemies behavior after discussion. 

# Stage 7 

Note: Will write mutated mifa fish behavior later. 

# Stage 8 

## Regular Enemies 

<details>

<summary> Blight-Mantee </summary>

### Idle [required]

- [ ] When not noticing Hestmor, they can be seen meditating on the ground.

- [ ] If they are near a water body, then they can be seen gulping them water instead. [more of an animation thing that a gameplay one.] 

- [ ] **Detection:** When they notice Hestmor, they will get in a medium distance from her (100 units for test value), and will try to shoot her with their projectile. 


### Combat [required]
- [ ] For projectile, attack they shoot flesh from their noses. 

### Growl [required]

#### Level 1 

- [ ] In level 1 growl, their lamp will glow in morse code saying, "Danger! Danger!" in yellow color, and they will move 50 units back and continue the combat. 

- [ ] If they are engaged in melee combat with Hestmor, then they will move back 50 units and return to projectile. 

#### Level 2 

- [ ] In level 2 growl, their lamp will glow in morse code saying, "We may die, we may die!" in red color, and they will go stun at their place. 

#### Level 3 

(needs discussion)

- [ ] In level 3 growl, their lamp will glow in morse code saying, "It is that monster! It is true! She is the one who killed me before!" in red, and the Blight Mantee in confusion will damage itself by punching itself. Taking a few HP off. 

- [ ] If they are in a group, in confusion, the blight mantee may hit a friend instead.   


### Taking Damage [optional]
(Note: also check when shot) 

- [ ] if the player goes near them and melee them, they will switch to melee as well. This projectile is like a shotgun per se. 

- [ ] For melee, they will attempt to bite off Hestmor with their jaw.  




### Vulnerability [optional]

- [ ] When on their knees while vulnerable, and as their head rotates around, their two big teeth can be seen shaking at their places. 


### Desperation [optional]

- [ ] In kamikaze mode, they will remove two of their longer teeth, and holding them in their hand, they will attempt to slash/stab at Hestmor. 


### Dying [optional]

- [ ] In normal death, their head just detaches from their body and rolls on the ground, as the rest of the body falls before disintegration. 


### After Player Dies [optional]

- [ ] When Hestmor dies, they will go back to meditation, and the head lamp on their head will blink in morse code, "I am now Zagara, I am a part of him, he has accepted me." 

### Execution [optional]

- [ ] In fast kill, Hestmor will round-house kick as the head detaches from body, and then catching the head, she will take out the shotgun from it. 

- [ ] In slow kill, Hestmor will bite down on the enemy's head, and then rip their nose off, before puncturing the eyes of the enemy and splitting the entire head in half, and then taking the gun out of their body.  


### When Shot (optional)

- [ ] When they are shot for the first, they will only gradually move by 20 units and try to continue projectile.

- [ ]  It is at second hurt, that they will actually get closer for melee.

- [ ] While the sticky gun damage them a little because of the acid, they do not remain stuck at place unlike other enemies, because the nature of the sticky skin they have, they easily wither out of it. In fact, they may not even be stun at a place because of it. 


### Specific Behaviors [optional]

- [ ] While meditating their light on their head lamp may blink to say, "This enemy is not inside me. This voice is not me." 

- [ ] While drinking water, the head lamp will blink in yellow to say, "Perhaps clenching the thirst will make this mad voice in my head go away." 

- [ ] When they notice Hestmor, the lantern on their head blinks in "your enemy" in morse code. However, unlike other blinks, this blinking happens in red color to signify that the Zagara parasite is inside them.

- [ ] Whenever they get hurt, in morse code, their headlight blinks, "pain".

- [ ] When they are vulnerable, the headlamp in red will blink, "You cannot die. You must serve me." 

- [ ] When they melee, their headlamp blinks in yellow, "Get away, it hurts!" 

- [ ] When they shoot, their headlamp blinks in yellow, "The voice, it is telling me to kill this creature." 

- [ ] When Hestmor fails to kill them and they turn into kamikaze mode, their headlight will blink in yellow, "Death doesn't feel scary anymore."

- [ ] (super secret easter egg) if the player is recording their gameplay, then their headlamp may blink, "Why are you looking at the footage of the game when you can easily be playing it? Are you stupid?" 

- [ ] (in secret co-op mode) if in co-op mode with BOB, their headlamp will blink, "Hamburger, cheeseburger, Big Mac, Whopper" instead. 

- [ ] (super secret easter egg) If the player has tentacle mating music on (see weeseat dentacle) then their headlamp will say, "Ooo, sugoi kawaii. Mesa want some tentacle in my bussy." 

- [ ] (super secret easter egg) If they player replaces the stage music in the audio files with the Rick Roll, the headlamp will sing the entire lyrics with the song as it plays. (Note: this one might be tricky in case we want to keep the blinking in line with the music.)    

</details>

## Environmental Enemies 

<details>
<summary> Mwandora </summary>

Note: I won't be lying chief, their entire mechanical function is almost 1-to-1 copied from the baby enemies in Splatterhouse, with few minor tweaks and behaviors here and there. For more information, you can check this video: https://www.youtube.com/watch?v=rs8ycSFnU-M

### Idle [required]

- [ ] If the egg doesn't notice Hestmor, then there are small bubbles blowing at its spawn point. 

- [ ] **Detection:** When the eggs notice Hestmor in 50 unit distance from themselves, then they swell open and start floating in the air.
 

### Combat [required]

- [ ] Upon approx 3 or 5 seconds after floating, the bubbles burst and the baby falls to the ground. Then it makes its way towards Hestmor to sting her. 

- [ ] If Hestmor's body touches the egg, it bursts early. 

- [ ] The enemy dies once it stings Hestmor. 


### Growl [required]

#### Level 1 Growl 

- [ ] In level 1 growl, the egg's hatching will be delayed by 1 second. 

- [ ] If the egg is already hatched, then the creature will miss its first sting towards Hestmor. 

#### Level 2 Growl 

- [ ] In level 2 growl, the egg's hatching will be delayed by 2 seconds. 

- [ ] If the egg is already hatched, then the creatures will retreat for 3 seconds.

#### Level 3 Growl 

- [ ] In level 3 growl, the egg's won't hatch even if they touch Hestmor's sprite, and will remain hatchless for 5 seconds. 

- [ ] If the egg is already hatched, then the creature will go stun and roll itself into a ball. 

![image](https://github.com/user-attachments/assets/fe5c5635-380a-4fdc-bb75-6f38bdd1f166)


### Taking Damage [optional]

- [ ] The egg dies in one hit. 

- [ ] If the baby is meleed, it will curve itself in a ball for 1 or 2 seconds, before coming back up to sting again. 



### Dying [optional]

- [ ] If this egg is shot or meleed down before the baby develops, then the egg goes red, falls to ground, and deflates all the blood out of it.

- [ ] If the baby is killed by Hestmor before it can sting, then the same animation of the body melting and dying plays that does when it successfully stings hestmor. 



### After Player Dies [optional]

- [ ] If the player dies, then one of them will attach themselves to Hestmor's head. (you know where the reference is going) 

![image](https://github.com/user-attachments/assets/f859ab60-d5c0-49be-8412-30d38ac0d18c)



### When Shot (optional)

Same thing as shot when meleed (read taking damage section) 


### Specific Behaviors [optional]

(most of this is sfx, but just writing here as a reminder to myself)

- [ ] They have gradual crying sfx from the point that they are bubble to the point they hatch. 

- [ ] Upon their death, terrible baby crying sfx is heard. 

- [ ] (super secret easter egg; new game +) If in new game+, you decide to kill patches right away and develop love with spider-mother, then arriving at Level 8, the player will find all the mwandora eggs crushed and killed, with no mwandora to spawn. Perhaps to add more to that, in one of the walls behind Hestmor, in the web spider-mother will leave a heart symbol and in middle of that heart symbol, will be mark of her kiss -- except, instead of lipstick its blood. (needs discussion)  

- [ ] (super secret easter egg) If the stage music is replaced by the tentacle mating music, then upon bursting, instead of stinging hestmor, they will just dance at a single. 

- [ ] (easter egg) if the player takes a screenshot for the first time (by pressing F12 on steam or if we are able to determine by any other means), then the creature will roll itself into a ball, and an achievement, "Camera Shy" will pop up.  

</details>

# Boss of stage 8 - Yougona 

Will write this later. 

# Bonus level - Morrikan 

Will write it more 

# Stage 9 

Will write armored icarasia behavior after discussion. 

# Stage 9 - Boss: Jumangura 

Will write this one later. 

# Stage 11 

Will write mechanical workings of all Zagara phases after discussion. 

# Stage 12 

Will write mechanical workings of all Zagara phases after discussion. 