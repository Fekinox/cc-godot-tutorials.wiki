# Lesson 1
### Table of Contents
* [Scenes and Nodes](#scenes)
* [Node2D and Sprites](#sprites)
* [Sprite Properties](#properties)
* [Homework](#homework)
* [Challenges](#challenges)

## <a name="scenes">Scenes and Nodes</a>

Nodes are the fundamental building blocks of Godot projects. They come in many varieties, each performing their own specialized function: nodes that display images, nodes that have 3D models, nodes that play sound, nodes that check for collisions, and many others. 

A powerful property of nodes is that they can be made children of other nodes, or have other nodes as children. This allows us to create a hierarchy of sorts in our Godot projects, which makes them much easier to organize. We can think of our game objects as collections of nodes, working together to create complex programs.

Here's an example node hierarchy of a Pong game:

![:)](https://i.imgur.com/ZtUsIDW.png)

As you can see, we begin with a root node, and three nodes (ball, paddle1, and paddle2) to represent the respective game objects. Each object has both a sprite and a collision object, and that collision object needs a collision shape to detect and react to collisions.

As our projects get larger and larger, our node tree will rapidly bloat in size, and it becomes tougher to manage. Very few games have just *one* enemy or *one* platform, and repeatedly duplicating the same sets of nodes quickly gets overwhelming. This is where **scenes** come into play. Scenes are essentially 'branches' of a node tree that we can break off into separate files in our Godot projects. These files can be saved to disk and loaded back, and they can also be *instanced.* Let's say that you want a hundred enemies to spawn: that can be done by creating a hundred instances of a scene. We won't get into the specifics of instancing until a later tutorial.

## <a name="sprites">Creating a Node</a>

With all that technical stuff out of the way, let's get started!

We're going to work with 2D nodes, so let's switch out of the 3D viewer. By clicking "2D" at the the top of the screen, we can enter the 2D editor, which looks like this:

![:)](https://i.imgur.com/dyXx6WD.png)

The intersection of the red and green lines is the *origin,* where all newly created Node2Ds are placed. The blue box extending down and right of the origin is the *viewport,* which is the visible portion of the screen.

From a new project, create a node by clicking on the plus sign in the Scene window, or pressing Ctrl A.

![:)](https://i.imgur.com/2epkKgT.png)

Find Node2D, expand the list to show all its children, and scroll down until you find a blue box with a smiling face: that's the Sprite node. As a much faster alternative, you can simply type "sprite" into the search bar to find it.

![:)](https://i.imgur.com/mmReIli.png)

The Sprite node has been created, but there's a small problem: there isn't an actual sprite. That can be fixed, however!

By now, you probably noticed that your new Godot project came with this little guy:

![:)](https://i.imgur.com/cnTusXp.png)

We're going to use this image as our sprite. Select the Sprite and go to the Inspector in the bottom right. You should see a list of properties of the sprite, including its texture, which is currently null.

![:)](https://i.imgur.com/FxFStpi.png)

Click on the drop-down and select "Load," look for icon.png, and set that as the sprite's texture.

If everything went according to plan, then the sprite should appear at the scene's origin:

![:)](https://i.imgur.com/AHocKVS.png)