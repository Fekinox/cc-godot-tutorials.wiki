### Table of Contents
* [Scenes and Nodes](#scenes)
* [Creating Nodes](#create)
* [Saving a Scene](#save)
* [Homework](#homework)
* [Challenges](#challenges)

## <a name="scenes">Scenes and Nodes</a>

Let's begin by briefly going over how the Godot engine works.

Every game in Godot can be modeled as a hierarchy of **nodes.** Nodes are simple objects that each perform some specialized function- they can create graphics, process collisions, play sounds, and so on and so forth. Nodes can be made to run scripts that allow them to interact with the world and other objects, and if the default set of nodes doesn't suit your needs, you can easily extend a class of Node and implement your own functions.

The most powerful feature of nodes, however, is that they can have other nodes as children of itself. In other words, nodes are essentially containers that hold other nodes within themselves, and this simple feature allows us to model complex game systems as nothing more than a tree of nodes working in unison.

A **Scene** is a collection of nodes arranged in a hierarchy. All Scenes begin with a single node- the root node- at the highest level, with all other nodes as children or descendants of the root node. For example, this is what a Pong game would look like as a scene:

![pong](https://i.imgur.com/bbQv2qp.png)

The relationships can be easily expressed by using "has a." That is, the **Main** node (which manages the game and all its state, such as score) "has a" ball and two paddles, and each game object "has a" sprite and a collision detector. Each collision detector also "has a" collision shape to test collisions with. This entire hierarchy is a scene, but we can break off any node- say, the **Ball** node for instance- and save it as its own separate scene.

Now, what if you wanted to make something like Breakout? Would we need to make a node for every single block in the game? Of course not! You can create a scene to represent a block in the game, and then repeatedly **instance** it to populate your game world with blocks. This also makes editing a breeze- let's say you wanted each block to explode into particles when it gets hit. It's just a matter of editing the single Block scene, which will affect all of its constitutent instances.

If this is a lot to take in, don't worry. We will dive deeper into each of these concepts as we progress through these tutorials.

## <a name="create">Creating Nodes</a>

With all that technical and theoretical stuff out of the way, let's put this into practice!

We're going to mainly use the 2D editor for these tutorials, mainly because it's far less complex than 3D.

From a new project, create a node by clicking on the plus sign in the Scene window, or pressing Ctrl A.

![:)](https://i.imgur.com/2epkKgT.png)

First, we want to create a **Main** node to hold our objects. The node doesn't have to do anything special, so we're just fine with creating a simple featureless Node. Select it in the menu, hit Create, and it should appear in the sidebar. Double-click the new Node to give it a name.

![newnode](https://i.imgur.com/zA8cwZX.png)

### Label

You can't really get much more plain than a **Label.** A Label simply displays some text on the screen.

With the Main node selected, create another node, and look for a Label. Label is under the Control class of nodes, so you can look under that category, but it's often quicker to just use the search bar at the top to find the node.

![labelsearch](https://i.imgur.com/TsicVTB.png)

Now with our Label selected, we must change its properties so that it can actually display text. Let's look in the Inspector.

![inspector](https://i.imgur.com/CmEIz0R.png)

**Text** is the only property we need to worry about right now, so double click it and type in whatever message you'd like. When you hit Enter, your text should now be visible inside the viewport!

![tada](https://i.imgur.com/PDP9Tq3.png)

You can click on the text in the viewport and drag it around wherever you'd like.

### Sprite

Let's create another visual object. Select the Main node, and create a new **Sprite.** Sprite is under the Node2D category.

Now, every new Godot project comes with a default image:

![:)](https://i.imgur.com/p7nHvEo.png)

We're going to use this image as our sprite. With our Sprite selected, our Inspector shows a different set of properties. The one we care about is Texture, so click on that to set a new texture for our sprite.

![:)](https://i.imgur.com/FxFStpi.png)

Click on the drop-down and select "Load," look for icon.png, and set that as the sprite's texture.

If everything went according to plan, then our new sprite should appear at the scene's origin:

![:)](https://i.imgur.com/AHocKVS.png)

And, like the Label, we can move it around inside the scene.

## <a name="save">Saving the Scene</a>

Now we're ready to save the scene. Press Ctrl S to open the save dialog.

![save](https://i.imgur.com/dxdwoaM.png)

It's often good practice to create a new folder or two to organize our files, but for something this tiny it isn't all that necessary. Name the new scene whatever you'd like and save it.

Before we can run it, we need to tell Godot what scene should be the "main" scene. That can be done by going to the top left and opening Project > Project Settings. From there, select Application > Run to bring up this window:

![run](https://i.imgur.com/FknAwdI.png)

Under "Main Scene," click on the folder on the right to open the filesystem browser, and select our scene.

With that out of the way, let's run our project. Click the Play button at the top of the window, or press F5, to run our project. It should look something like this, if everything has worked fine.

![finished](https://i.imgur.com/oSYMpif.png)

That's all! Next tutorial we will start to add some interactivity to our games, and begin to work with Godot scripting.

## <a name="homework">Homework</a>

Not much for this one. Follow along with the tutorial and post a screenshot of the finished work.

## <a name="challenges">Challenges</a>

* Select the sprite, and look under the Node2D > Transform tab. Mess around with the properties there, and see what effects they have on the sprite.
* Using the properties of Label, try finding a way to create word-wrapped text.
* In the scene editor, drag the Label node onto the Sprite node so that the Label is a child of the Sprite. Observe what happens when you move the Sprite around, and explain why this is so.

Solutions and explanations for the homework and challenges are shown [here.](https://github.com/Fekinox/cc-godot-tutorials/wiki/Lesson-1-Homework-and-Challenges)
