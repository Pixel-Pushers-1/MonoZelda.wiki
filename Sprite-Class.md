#### Public Properties:
- SourceRect (Rectangle)
- NumFrames (int)
- Size (float)
<br>*(Size is a __multiplier__ value, not the pixel size of the destination rect. Destination rect size will be [source rect * size].)*
- Anchor (AnchorType enum: center, topLeft)
<br>*(Anchor describes the origin of the sprite. For example, Position will be in the center of the sprite if [Anchor == AnchorType.center].)*
- Animating (bool)

#### Other Data:
*Other necessary data is passed in from SpriteDict and not stored internally:*
- Texture (Texture2D)
- Position (Point)
<br>

*(this wiki page will continue expanding as I fill out all the pages for sprite drawing.)*