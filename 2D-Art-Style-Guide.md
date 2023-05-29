# 2D Model Style Guide
## Intro
This is a style guide for 2D artists which consists of making and animation sprites of 2D backgrounds, objects, and characters. The environmental and monster design style of this game will be similar to that of [Contra III - The Alien Wars](https://youtu.be/uxJ5XbYWMpA) and [Super Castlevania IV](https://www.youtube.com/watch?v=jd7P7niYimk), both of which are one SNES. However, the sprite quality itself will be of 32-bit, similar to games like [Castlevania Symphony Of The Night](https://www.youtube.com/watch?v=5HnhPNS0rqM), and [Oddworld Abe's Odyssey](https://www.youtube.com/watch?v=cbCVo00L1Xo).

Some of the artistic inspiration and imagery is also inspired from the 1998 point and click adventure game, [Sanitarium](https://youtu.be/gjjqY5J5tfw). 

## Sprite Parameter
[TO BE FILLED]

## Guidelines to Exporting 2D Sprites To Godot 
Each kind of sprite must follow the rules below, but regardless of type, all sprites must follow a few guidelines:
- Sprites must be saved in their appropriate folder. Characters have their own folders inside the `actors` folder. Objects are saved in the `props` folder. Backgrounds are saved in the `backgrounds` folder. Avoid saving all sprites at the root of the folder; instead, create new folders for each character/object/background, and group all of their sprites there
- Since the sprites are separated in folders, their names do not need to reflect exactly what they are. Instead of naming sprites like `character_bob_walk_sheet`, you can just name it `bob_walk_sheet`, or even `walk_sheet`, since that Sprite Sheet will be placed inside `actors/bob`, and thus it's obvious which character it belongs to

### Character Sprites 
Animated characters sprites (a.k.a. most of them, most likely) need to be exported with all animations frames present in a single image (also known as a Sprite Sheet). All of the sprites from that sheet MUST have the exact same dimensions, even if this means some empty space will be present in some sprites. The final image must be exported as a PNG with transparent background, and each frame should have some margin to separate them from each other. Each Sprite Sheet must be dedicated to a single animation (so Walking will be it's own sprite sheet, while Taking Damage will be another, for example).

### Background Sprites
Backgrounds can be exported as either JPG or PNG. If no transparency is needed, consider using JPG to reduce the final size. Background should always be split so that each layer is it's own image. To allow for parallax and make it easier to position them in a scene, having separate layers is preferable

### Object Sprites???
If the object is static, just export it as a PNG. Otherwise, follow the same rules as Character Sprites