This class is responsible for drawing all [SpriteDicts](https://github.com/Pixel-Pushers-3902/MonoZelda/wiki/SpriteDict-Class).

<br>

### Priority Number
`SpriteDicts` with *lower* priority numbers will get drawn first, i.e. `SpriteDicts` with higher priority will end up on top.
<br>`SpriteDicts` with the same priority will be drawn in some undefined order.
<br>For example, background images should have a very low priority number so they are drawn first, and everything else with a higher priority number will be drawn on top.
<br><br>Convention:
<br>*(this is just for example, we can nail down exact numbers later.)*
- Backgrounds: -10
- Blocks and Walls: 0
- Items: 5
- Enemies: 10
- Player: 15
- Projectiles: 20

<br>

### Methods
#### `static void RegisterSpriteDict(SpriteDict spriteDict, int priority)`
Registers `spriteDict` with the `SpriteDrawer` with the specified priority number to be drawn every frame.
<br>TBD: Method to unregister `SpriteDicts`

#### void Draw(SpriteBatch, GameTime)
`SpriteDrawer` will draw all registered `SpriteDicts`.
<br>**Note: This method should only be called from Game1.**
