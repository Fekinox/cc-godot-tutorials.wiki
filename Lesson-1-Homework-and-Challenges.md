[[Back to main|Lesson-1:-Scenes,-Nodes,-Sprites,-Labels]]
### Table of Contents
* [Homework](#homework)
* [Challenges](#challenges)
  * [Sprite Properties](#properties)
  * [Word Wrap](#wrap)
  * [Transform Inheritance](#inheritance)

## <a name="homework">Homework</a>

If everything has been done correctly, it should look something like this.

![finished](https://i.imgur.com/oSYMpif.png)

Don't worry, later homework assignments will allow you to get a lot more creative than this.

## <a name="Challenges">Challenges</a>

### <a name="properties">Sprite Properties</a>

Sprites, as well as all other children of the Node2D class (which comprises all nodes that operate in two-dimensional space) have specific properties.

**Position** is a vector quantity that defines where an object is in 2D space. Right is in the positive x direction, and down is in the positive y direction (opposite what you'd expect)

**Rotation** defines how much an object is rotated around its pivot (more on that later). Positive values indicate clockwise rotation.

**Scale** is how much an object is stretched or squashed in a given dimension. Like Position, Scale is a vector quantity, and each dimension can be scaled differently.

When Sprites are drawn, they are offset a certain distance from their **origin.** When selecting a sprite in the 2D editor, the origin is shown as a 2D crosshair. By default, the origin is at the center of the sprite, but unchecking the **Centered** flag will bring the origin to the top left of the sprite.

![origin](https://i.imgur.com/TupYpti.png)

The **Offset** value is a vector that defines how far a sprite is displaced from its origin position. As you'd expect, positive values move the sprite relatively rightward/downward, and negative values leftward/upward.

The 2D editor allows for manipulation of all of these properties with ease:

* Dragging an object changes its position. Duh.
* Holding Ctrl and dragging an object will rotate it.
* Dragging the orange circles around an object when it is selected will scale it.
* Pressing V with an object selected will place the object's origin at the mouse cursor. Holding Shift and V and dragging will position the sprite itself around the origin.

### <a name="wrap">Word Wrap</a>

Enabling the **Autowrap** flag inside of the Label node will make text inside automatically wrap to fit its bounding box, stretching vertically to accommodate.

![lorem ipsum](https://i.imgur.com/BjOdaTp.png)

Enabling the **Clip Text** flag, however, crops out all text that doesn't fit the bounding box.

![clipping](https://i.imgur.com/ouIdq1Q.png)

Enabling both flags is a mixture of both: it will wrap text that exceeds the horizontal bounds, but will clip out all
text that exceeds the vertical bounds.

![clipnwrap](https://i.imgur.com/Od89IC0.png)

### <a name="inheritance">Transform Inheritance</a>

When you made the Label node a child of the Sprite node, you'll notice that it moves a considerable distance. But if you look at the Label node in the inspector, its position hasn't changed at all! What could cause this?

This is a powerful property of nodes- they can inherit traits from their parents. In this case, the Label is inheriting its position from the Sprite, and is adding its own position to it. The position you see in the inspector is not the Label's actual position, but rather the Label's position *relative to its parent.*

Other transformations can be inherited by the Label node. In the example below, the Sprite's rotation and scale properties are inherited by the Label.

![propinheritance](https://i.imgur.com/YQKp5Pb.png)