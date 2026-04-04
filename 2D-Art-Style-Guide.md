# 2D Art Style Guide
## Note: Please Read (Courtesy of HHK187 on Discord October 13, 2024 1:03 PM (IST) 

Whenever you try to name a file and want to forward it to a programmer, there is some rules that you'd have apply
1. No Spaces between words. Exemple : hestmor 1.png => hestmor_1.png
2. Camel Casing. Exemple : hestmorjumping2.mp3 =>  HestmorJumping2.mp3

It's just general rules, if you don't respect them here, it's fine, we rename them anyways, but in a professional environment it's kinda important.



## Intro
This is a style guide for 2D artists which consists of making and animation sprites of 2D backgrounds, objects, and characters. The environmental and monster design style of this game will be similar to that of [Contra III - The Alien Wars](https://youtu.be/uxJ5XbYWMpA) and [Super Castlevania IV](https://www.youtube.com/watch?v=jd7P7niYimk), both of which are one SNES. 
Some of the artistic inspiration and imagery is also inspired from the 1998 point and click adventure game, [Sanitarium](https://youtu.be/gjjqY5J5tfw). 

The game at behest of lead artist, is now 64-bit 2d sprite. 

At behest of lead artist mint, for now, we have a 3-5 shade of different color, per sprite limit. Though it is flexible to change. 


## Sprite Parameter
* Sprite Art should be facing right. 
* Maintain symmetry where possible. 
* 200ms sprite frame speed. 
* 3-5 shade limit (not manditory but try to maintain if possible).
* 8 Frames Per Animation (Normal). 
* For Euyor Boss Fight Of Stage 1 : 10 frames. 

## Guidelines to Exporting 2D Sprites To Godot 
Each kind of sprite must follow the rules below, but regardless of type, all sprites must follow a few guidelines:
- Sprites must be saved in their appropriate folder. Characters have their own folders inside the `actors` folder. Objects are saved in the `props` folder. Backgrounds are saved in the `backgrounds` folder. Avoid saving all sprites at the root of the folder; instead, create new folders for each character/object/background, and group all of their sprites there
- Since the sprites are separated in folders, their names do not need to reflect exactly what they are. Instead of naming sprites like `character_bob_walk_sheet`, you can just name it `bob_walk_sheet`, or even `walk_sheet`, since that Sprite Sheet will be placed inside `actors/bob`, and thus it's obvious which character it belongs to

### Naming Convention when exporting Spritesheets
- When sprite is exported in Aseprite/other art software, have it named as "(Number of Columns)x(Number of Rows)-hestmor.png"
- An easy way to determine the number of columns/rows in the new sprite sheet is to check the canvas size. Each frame is 100px x 100px. Just divide by the column and row size by 100px. 
Example: 
> Canvas size is 1300px x 1200px, the spritesheet name should be named as "13x12-hestmor.png". 
<img width="357" height="89" alt="image" src="https://github.com/user-attachments/assets/5d673d7d-e35b-4bff-814b-b83122eb0ab9" />


### Character Sprites 
Sprite Sheets should be created with the following rules in mind:
- The character must be facing RIGHT, unless the animation explicitly requires it to face left
- Every sprite must be sized correctly, based on the other characters. The sprites will not be resized during implementation, so make sure to create each sprite with the correct size
- Multiple Sprite Sheets can be created for a character, if needed. Each Sprite Sheet must be used for a specific group of animations. For example, "walking", "running", "crawling", etc., can all be placed in the same Sheet. Avoid creating a single Sheet that's too big, but also avoid creating multiple tiny Sheets
- Every sprite of a sheet must have the EXACT SAME DIMENSIONS. If you character usually occupies a 100x100 px space, but one frame in the same Sheet needs 200x200 px, then EVERY sprite must be 200x200, even if it means including empty spaces around the sprites. If a Sheet cannot be automatically divided in a grid, then it's useless and needs to be redone
- Comments ideally should not be included in the Sheet, but they may be present if needed. If alignment marks are needed, for example, when a character is climbing a ledge or interacting with another object, they can also be included. In both cases, comments and marks should be a specific color (255, 0, 255 in RGB, resulting in a strong pink) that will be automatically filtered out later
- Except in very rare situations, the animation should not move the sprite. For example, if a Sheet contains a Jump animation for a character, every sprite must be created assuming the character will be moved correctly while the game runs, instead of starting the animation with a lot of empty space above the character and then moving the character up during the animation (exception exist, but they will be stated before the drawing process begins)

### Background Sprites
Backgrounds can be exported as either JPG or PNG. If no transparency is needed, consider using JPG to reduce the final size. Background should always be split so that each layer is it's own image. To allow for parallax and make it easier to position them in a scene, having separate layers is preferable

### Object Sprites
If the object is static, just export it as a PNG. Otherwise, follow the same rules as Character Sprites.

# In-betweener guideline 

* Main Sprite Artist makes 1st frame, middle frame, and last frame. 

* The inbetweener adds frame in between. 

# Some references 

## Google Sheet of Enemy Bio 

(Note: Currently only includes Stage 1 Enemies) 

https://docs.google.com/spreadsheets/d/1NSR0WaBQssJBz2zv5p5QPHDSvqRc-V03dXpLcZ5x3ys/edit?gid=0#gid=0

# Level Design blocking guide 

* Every block should be 64x64 pixel. 

* Each room should be its own file so that it is easier for it to load in godot. (Like me almost burning vitor's pc with the level 2 blocking is impressive. :v ) 

* Outside of stairs and slopes, don't try to make complex designs with the blockings. Make sure the stairs and slopes are well defined. No need to explain the complexity of the bottom part of a platform or other stuff with the blocking. Leave that to the artist and keep it simple. 

* Make sure to use blocks like that of water in stage 2 in separate layer, where they maybe nothing but an overlay. 

* [Vitor need some reccomendation on how I can leave notes in the blockings. Say I want them to move side ways upon player interaction, how do I leave a note there in godot, or should I just use a different tileset to say display a different functionality of the environment like i am already doing.] 

* [Will fill the criteria for ceiling to ground distance when we have ran some tests.] 

* Try to keep obstacle heights like spike balls more accurate to what is desired for better testing. 

* Each stage with some exceptions is represented by 10 rooms. Though the 10th room is only reserved for boss fights and the blockings are to be only constructed after proposed boss fight mechanics are well defined and animations have been made to define the core height and stuff. 

* Each stage will have one or two unique gimmicky platform or other stuff to spice things up in a gameplay sense. So make sure to discuss these aspects before hand and check location wiki if necessary to include those things.

* Speaking of unique gimmicky platform and other stuff, make sure to represent them with a separate tile color so it easy for the programmers to distinguish on what their functionality is supposed to be.  

* Try to follow the proposed outlines made on the square grid notebook but feel free to experiment and change things as necessary. The outlines are there to give general ideas. 

* [Vitor feel free to leave any more suggestions you have, I think most are defined. In case you leave any more, then inform me so we can discuss what is and isn't viable.]    

* [Also, vitor. I know it is a dumb question, but should the new game+ area be in a separate layer as well. And a separate layer from the overlay layers like that of water and background non-interactable assets? I know it should be, but just asking at a risk of sounding like a total dumbass.] 
