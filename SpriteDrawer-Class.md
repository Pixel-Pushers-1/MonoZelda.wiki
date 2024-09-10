This class is responsible for drawing all [SpriteDicts](https://github.com/Pixel-Pushers-3902/MonoZelda/wiki/SpriteDict-Class).

### Design Pattern
*(This is unfinalized)*
<br><br>SpriteDrawer will probably be a singleton, though universal access is not necessary as only Game1 and SpriteDict need to access SpriteDrawer. 

<br>SpriteDicts, upon creation, will register themselves with SpriteDrawer with a priority number to be drawn.
<br>By necessity, Game1 needs to tell SpriteDrawer to draw every draw frame, as well as pass along some objects like SpriteBatch and GameTime.
<br><br>

#### Priority Number
SpriteDicts with *lower* priority numbers will get drawn first, i.e. SpriteDicts with higher priority will end up on top.
<br>SpriteDicts with the same priority will be drawn in some undefined order.
<br>For example, background images should have a very low priority number so they are drawn first, and everything else with a higher priority number will be drawn on top.
<br><br>Convention:
<br>*(this is just for example, we can nail down exact numbers later.)*
- Backgrounds: -10
- Blocks and Walls: 0
- Items: 5
- Enemies: 10
- Player: 15
- Projectiles: 20

### Methods
#### void Draw(SpriteBatch, GameTime)
SpriteDrawer will draw all of its stored SpriteDicts.
<br>**Note: This method should ___only___ be called from Game1.**

<br><br>*(This wiki page will continue to expand as I work on sprite drawing stuff.)*