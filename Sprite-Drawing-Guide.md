# How to draw sprites :D

## Note: these classes are not implemented yet, so for now this is just a plan for future sprite drawing.
<br>

### Create a SpriteDict
#### Create a [SpriteDict](https://github.com/Pixel-Pushers-3902/MonoZelda/wiki/SpriteDict-Class) and store a reference to it in your class.
*(As stated in the SpriteDict page, the method for doing this is not decided yet.)*

In general, there should only be one SpriteDict per object, as every SpriteDict draws exactly one sprite at a time.
<br>

<br>

### Changing the position of the sprite
#### Changing the sprite's position is as simple as calling ```spriteDict.Position = somePoint```.
*(```spriteDict.Position += somePoint``` may work as well, but I'm not sure. I can add a method for something similar if not.)*

The position is stored in the SpriteDict, so no need to update it if the position hasn't changed.
<br>

<br>

### Changing the sprite
#### To change the sprite being drawn, call ```spriteDict.SetSprite("spriteName")```.
The current sprite being drawn will be swapped out for the sprite associated with spriteName.
<br>Just make sure that the string reference is correct!
<br>

<br>

### Other options
The SpriteDict class also features some other methods for manipulating sprites, which can be viewed on its [wiki page](https://github.com/Pixel-Pushers-3902/MonoZelda/wiki/SpriteDict-Class).
<br>For example, ```spriteDict.Enabled = false``` can be used to disable the sprite drawing.

<br><br>*(this page may be expanded upon as I work on sprite drawing.)*
