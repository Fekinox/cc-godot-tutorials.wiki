### Table of Contents
* [Node and Scene Manipulation](#nasm)
  * [Referencing Nodes](#references)
  * [Creating Nodes](#nodecreation)
  * [Instancing Scenes](#instancing)
* [Scene Singletons](#ss)
  * [Scene Switcher](#sceneswitch)
  * [Global Data](#global)
* [Homework](#homework)
* [Challenges](#challenges)

Please download the Lesson 4 pack from [here.](
https://mega.nz/#!74VQRDyQ!ftrjUjO7KSPCaPNdVM5Atc8Ph4DvmeQyMkm8AQX4yZ8
) It contains the projects that will be used in this lesson.

# <a name="nasm">Node and Scene Manipulation</a>

## <a name="references">Referencing Nodes</a>

Signals work well when a node doesn't know or care who its message is directed to, but often times using signals can be fairly... clunky. Thankfully, Godot spares you from having to declare signals everywhere by allowing us to simply grab nodes by reference and access them directly. This is done via the `get_node()` command.

`get_node()` can accept either a relative path (starting from the node calling the script) or an absolute path (based from the 'root' node aka the Viewport) depending on what argument you give it.

Here's an example. Let's say we have a scene hierarchy that looks something like this, and we want a script called from node B to be able to access all the other nodes.

![hierarchy](https://i.imgur.com/3VFSSy5.png)

Using `get_node()`, getting these nodes is trivial.

![getnodedemo](https://i.imgur.com/k2OFZDI.png)

Now, a more practical example- grid based movement. This was a challenge from the last lesson, and we'll tackle it now, using our knowledge of timers and node manipulation. We want the player to move at fixed intervals in a "grid" of sorts while input keys are being held.

Let's start with a basic framework for our sprite that deals with input detection. This is similar to the previous one, but with a few tweaks added (mainly making diagonal movement impossible)

![frame](https://i.imgur.com/yTDx0Nw.png)

In the scene editor, give our Sprite a Timer as a child node. Set its wait time to something fairly short (less than half a second would suffice, so things aren't *too* choppy), ensure the Autostart and One Shot flags are false, and connect its `timeout()` signal to the following function in the Sprite:

![movefunction](https://i.imgur.com/ck9gNpF.png)

Now, in order to manipulate this timer, we need a reference to it, so declare an onready variable called `timer` and assign it the reference via `get_node()`.

Now, how do we use this timer to help with our logic? Well, we want the timer to start once we start holding any key (if it hasn't already started) and to stop once we release all keys (if it hasn't already stopped) When we first start moving, we would probably want to run the movement function first just so there isn't a delay to the movement.

![timercode](https://i.imgur.com/LX57QkL.png)

Run the scene, and it should provide the desired results: the sprite can move around in a square grid.

## <a name="nodecreation">Creating Nodes</a>

Sometimes, it may be more convenient to create nodes manually than to add them as children in the scene editor. Let's go back to our timer example, but instead of using an already declared timer, we'll use our own:

![newtimer](https://i.imgur.com/N2IazHa.png)

We'll have to do some things in the `_ready()` function before this node is ready to be used. Firstly, all nodes that are created using this method are *not actually* part of the current scene yet. They must be added as a child of the Viewport or another node using `add_child()`. We also need to set its default `wait_time` property to something more reasonable.

![timer2](https://i.imgur.com/sRwYQTr.png)

One more thing we're missing- how do we connect the node's `timeout` signal to the function? That can be done using the `connect()` function from the timer. It has three arguments- the name of the signal, the node that the signal targets, and the function in the node that the signal calls.

![timer3](https://i.imgur.com/m69UrhG.png)

With all this, run the scene, and it should have the same results as before.

## <a name="instancing">Instancing Scenes</a>

Now, manual creation and editing of nodes works for dead simple nodes with minimal properties, like labels and timers. But, if you remember all the way back to the first lesson, I went on and on about how *scenes* were such a wonderful organizational tool, and how we can use them to save us the hassle of managing each individual node on our own. Now that we're ready, let's dive into instancing scenes.

### Instancing in the Editor

Once you open the Lesson 4-1 project, you should find two scenes- a barebones Main scene and a Sprite scene that contains a sprite. If we right click the Main node in the Main scene, we have an option to instance a child scene:

![instance1](https://i.imgur.com/ox6pa1t.png)

Clicking it opens a file browser. Look for `Sprite.tscn` in the menu, open it, and bang, our Sprite scene appears in the Main scene just like that. We can duplicate it (Control-D) and move these instances around, as if they were any other node.

You may notice that the instanced sprites have a little clapperboard next to them:

![clapper](https://i.imgur.com/O3GbNSc.png)

Clicking on it will open the instance's scene in the menu.

Now, here's where instances get interesting. Let's modify our sprite a little bit:

![actually a lot](https://i.imgur.com/IwWZdHe.png)

If we save the Sprite scene, and look back into our Main scene...

![boom](https://i.imgur.com/61Oc6VL.png)

All the instances update automatically! We could add a node as a child to the Sprite scene, and all of its instances would inherit it:

![childinheritance](https://i.imgur.com/nDwq92e.png)

And better yet, if we give the Sprite a script...

![scriptsprite](https://i.imgur.com/qvxo9L4.png)

If we run the Main scene, we should see a whole bunch of spinning, stretched sprites!

Now, this doesn't mean that all instances *have* to be completely identical. To show this, let's replace the constant value in the Sprite script with an export variable:

![exportvar](https://i.imgur.com/7qn5jvK.png)

Going back to the Main scene, we can take some random instance, and set its rotspeed variable to something else:

![exportvar2](https://i.imgur.com/2cKBQaQ.png)

And if we run it, that instance should spin twice as fast as the others. This is a tremendously powerful property of export variables- they make editing specific instances a cinch!

### Instancing in GDScript

We don't have to do all of our sprite instancing in the editor- instancing is also fairly straightforward to automate via GDScript as well.

Remove all the instances from the Main scene, and give the Main node a script. Declare an onready variable `sprite_s`, and use the `ResourceLoader.load()` function to load a scene from the filesystem:

![sceneload1](https://i.imgur.com/kV6uREe.png)

Now, this works, but here's an alternate method of doing so. Instead of an onready variable, we could use an export variable:

![sceneload2](https://i.imgur.com/I8NBULb.png)

What's with the `(PackedScene)`? That's just a hint to Godot to tell us what the type of `sprite_s` should be- a PackedScene, the scenes that the Godot engine loads. If we look in the Inspector, we can see that indeed, we can load scenes into `sprite_s` from there, which is incredibly convenient!

![sceneload3](https://i.imgur.com/QJZqIVs.png) 

Either way, we should have a scene bound to a name. What do we do with it? We can use its `instance()` function to construct a new instance of a sprite like so:

![instancing](https://i.imgur.com/AhQNgc2.png)

Let's try something- randomly placing five sprites in the scene. Because we're dealing with random values, we need *randomize()* at the start of the `_ready()` function. Place down a `for..in` loop to give us the necessary repetition, and assign a sprite instance to a variable.

![instancing2](https://i.imgur.com/wbsm9gK.png)

Using the function `randf()` which returns a random real number between 0 and 1, we can randomize some properties of the instance. But wait, something's not right.

![missing](https://i.imgur.com/xRqjimd.png)

Oh, of course! We still need to add the instanced sprite as a child of the Main node!

![therewego](https://i.imgur.com/PDXz9Bm.png)

Running the program should give us the desired results: five randomly placed, randomly rotating sprites.

# <a name="ss">Scene Singletons</a>

Although Godot's scene system is very nice at splitting massive projects up into manageable, clonable pieces, it does come with a fundamental problem- it doesn't really allow for persistent global data. For example, a player's inventory, or a set of functions that you want accessible to all scenes. To solve this problem, we can make use of **AutoLoad** to automatically load nodes and scripts as *scene singletons.*

Scene singletons are nothing new- you've actually used a couple of Godot's default singletons at this point, `Input` (for input detection) and `ResourceLoader` (for loading resources) We're going to make our own custom singletons to handle changing scenes, and managing game data.

## <a name="sceneswitch">Scene Switcher</a>

Let's start with the most common use case for AutoLoad: a scene switcher. In the Lesson 4-2 project, we have two scenes, each with a button that is intended to take the user to the other scene, using some function, `change_scene().`

Well, actually, the SceneTree singleton *does* come with its own `change_scene()` function, which can work in this incredibly simple scenario. If we wanted to implement more complicated behavior when changing screens, however (such as a loading screen), it isn't enough.

That aside, we want to start by creating a new script as a *resource.* This can be done by clicking the button in the Inspector:

![newresource](https://i.imgur.com/neZkuF1.png)

This should open a new menu, where we have all sorts of game resources listed, such as textures, themes, sounds, and whatnot. We just care about scripts, so look for GDScript in the menu:

![newresource2](https://i.imgur.com/ivNJ5R1.png)

Save the new script as `global.gd.` Now, go over to Project > Project Settings, and switch to the AutoLoad tab:

![autoload1](https://i.imgur.com/yhyV5pb.png)

Under Path, type in the full path for the node (or use the file browser). The name should be set to "global" by default, but feel free to rename it to whatever you'd like.

![autoload2](https://i.imgur.com/DSJAK0D.png)

The script will now be loaded once we run any scene.

Anyway, back to the script editor. We want a variable that keeps track of the currently loaded scene (which will help us with managing it later). But how do we access it? Well, when Godot loads the first scene, it loads all the autoloaded nodes first, leaving the current scene as the last child. We can first get the root, and then the root's last child like so:

![curscene](https://i.imgur.com/D52cGM8.png)

With that out of the way, let's start writing our `change_scene()` function. But, there's something very important we should be careful of- unloading the current scene while it's in the middle of a function or process. At best, it will result in nothing happening or a quiet error, and at worst it will crash the game. To be safe, we should defer the scene change until the engine is idle by using `call_deferred()`

![changescene](https://i.imgur.com/TEROCZ7.png)

Inside the deferred function, we can get to writing our scene changing code. First, we want to delete the current scene, so we call `queue_free()` on it to queue it for deletion. Next, we'll load in the new scene using the resource loader, and assign an instance to the current scene. We add the scene as a child of the viewport, and then tell the scene tree to set the current scene to the new scene.

![changescene2](https://i.imgur.com/ggJkEma.png)

And that's complete! Now, let's go back into our scenes and implement these functions. The PanelContainers already have scripts attached and buttons connected to them, so we can just pop in our scene changing code:

![changescene3](https://i.imgur.com/vCYSKCu.png)

(The latter method of calling scene singletons is new to 3.0, I believe.)

Run the game, and clicking on the button should switch the scenes.

## <a name="global">Global Data</a>

Scene singletons, being like any other node, can also maintain global data. Let's give our global singleton a variable, `clicks`, that keeps track of the number of times we click on a button. In the `_ready()` functions of the panels in both scenes, we want them to display the number of times it has been clicked, and whenever the buttons are pressed, we want them to also increment the clicks counter.

![globaldata](https://i.imgur.com/p2arJ4f.png)

In this very simple example, these two scenes, both in separate files, 

# <a name="homework">Homework</a>

Use the Lesson 4-1 template to generate a 9x9 grid of sprites in the center of the screen. Here's some hints:
* `range(min, max) = [min, min+1, min+2, ... max-1]`
* `for i in [list]` runs the following block of code on each element in list, bound to the name `i`.

Also, don't forget to read up on the [vector mathematics](../Vector-Mathematics) section. It will save a bunch of explanation once we get to collision detection.

# <a name="challenges">Challenges</a>

TBD.

Next lesson will cover collision detection in detail, with the three types of colliding bodies (Area, StaticBody, KinematicBody) and raycasting.