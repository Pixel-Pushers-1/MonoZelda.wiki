This class acts as a dictionary of <string (spriteName), Sprite> for use in objects.
<br>After a SpriteDict is created, exactly one sprite will be drawn every draw frame.
<br><br>

### Construction:
This will be decided later. Some options for storing sprite data:
- One class per SpriteDict
- One masterclass for ALL SpriteDicts
- JSON files 

SpriteDicts could be initalized on game start, level load, or on a when-need-basis.
<br><br>

### Properties:
- Position (Point)
- Enabled (bool)
<br>*(No sprite will be drawn when ```Enabled == false```.)*
<br>

### Methods:
#### bool SetSprite(string spriteName)
Sets the currently-shown sprite to the sprite associated with spriteName.

Returns true if the set was a success, or false if it was not (for example no sprite was found with the name spriteName).
<br>*(Could change to be a void method that creates a warning or error when a sprite isn't found.)*

#### Sprite GetSprite(string spriteName)
Returns the sprite associated with spriteName.
<br><br><br>
*(this wiki page will be expanded upon as i continue work on sprite drawing.)*