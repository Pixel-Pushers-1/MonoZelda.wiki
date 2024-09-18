This class acts as a dictionary of sprites associated with sprite names for use in objects.
<br>After a SpriteDict is created, exactly one sprite will be drawn every draw frame.

<br>

### Construction:
`SpriteDict(Texture2D texture, string csvName, int priority, Point position)`
- `texture`: Texture for the `SpriteDict` to draw sprites from.
- `csvName`: Path of the CSV file that contains source rect and sprite data to populate the `SpriteDict`.
- `priority`: The priority value that [`SpriteDrawer`](https://github.com/Pixel-Pushers-1/MonoZelda/wiki/SpriteDrawer-Class) will use to draw all `SpriteDicts`.
- `position`: The initial position at which to draw the sprite.

<br>

### Properties:
- `Point Position`
- `bool Enabled`
<br>*(No sprite will be drawn when `Enabled == false`.)*

<br>

### Methods:
#### `void SetSprite(string spriteName)`
Sets the currently-shown sprite to the sprite associated with `spriteName`.

#### `void Draw(SpriteBatch spriteBatch, GameTime gameTime)`
Draws the currently set sprite.
<br>*Note: In general, this method should only be called by [`SpriteDrawer`](https://github.com/Pixel-Pushers-1/MonoZelda/wiki/SpriteDrawer-Class).*
