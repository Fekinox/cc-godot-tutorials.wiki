### Table of Contents
* [Scripting](#scripting)
* [Our first script](#first)
* [Signals](#signals)
* [Homework](#homework)
* [Challenges](#challenges)

## <a name="scripting">Scripting</a>

Now arranging complex node hierarchies is all nice, but what good are they if those nodes don't do anything? This is where **scripts** come into play. Scripts allow our nodes to interact with the game world, respond to player input, move around, etc.

Godot, as of version 3.0, offers several different scripting languages. **GDScript** is by far the most commonly used and the most well documented, and **VisualScript** is a visual, flow-based alternative for those without a programming background. **.NET/C#** is great for those who already have some experience with C# and don't feel like learning another language. And **GDNative/C++** allows for very low-level access to the engine, which is necessary for very performance-critical work. For the majority of these tutorials, we will stick with plain GDScript, although you are free to explore other languages on your own.

Before we start, it's highly recommended to have the [GDScript reference](http://docs.godotengine.org/en/3.0/getting_started/scripting/gdscript/gdscript_basics.html#doc-gdscript) handy. Here's a condensed form of the reference:

![reference](https://i.imgur.com/al8JVrv.png)

## <a name="first">Our first script</a>

To ease ourselves into this, let's create a script that makes a text label display a random number each time we load the scene.

Create a new project, and create a new scene with a single Label node. With that node selected, click the scroll with the green plus in the top corner to create a script for the node:

![newscript](https://i.imgur.com/lFyDm8s.png)

Doing so will bring up a dialog menu, but we don't need to check anything there, so just hit Create to enter the scripting interface.

![scriptwindow](https://i.imgur.com/RrVR1yI.png)

It's here that we can begin writing our script. To start, let's just insert this bit of code into the editor:

![snippet](https://i.imgur.com/0j7jfc9.png)

Let's break down each bit of the code here.

* `extends Label` states that this script inherits all the properties and functions of a Label. In this case, it allows us to modify its text property, which we'll get into a little later.
* `func _ready():` is one of the functions that all Nodes have in common. When implemented (in other words, given a function body) the `_ready()` function executes once a node is created and added to the scene.
* `randomize()` seeds the random number generator. Without this function, the random number generation functions will always return the same value. Not very random.
* As said earlier, all Labels have a `text` property that can be set equal to some text. In this case, we're giving it a formatted string, using the `randi()` function to get a random number and `%101 + 1` to constrain it in the range 1-100.

Now, if we save the scene and execute it, it should display a random number:

![randnum](https://i.imgur.com/8pmqkOa.png)

Tada! That's our first Godot script complete!

## <a name="signals">Signals</a>

Sometimes, when an event happens in a game- for instance, clicking a button in a menu- we want to notify other elements in the game. One method of such communication is **signals.** Signals are messages broadcast by nodes to all objects. Nodes can *connect* functions to signals, executing them whenever they receive the signal. Signals can also carry additional arguments that they can pass to functions connected to themselves.

For this lesson, [download the Lesson 2 folder](https://mega.nz/#!D5t1GR5K!CEaSI5Wlm8Jz3tXJRB6EewL3hHKGrvp8DslWh7DP9JM)- it contains the Godot project we'll be working in for this.

This template starts us off with a small panel containing a textbox and a button beneath it. We want to make the text change once we click on the button.

![pardon my amazing UI skills](https://i.imgur.com/LpVERVW.png)

Now, if we select the Button, and click the Node tab next to the inspector, we're greeted with this menu:

![nodetab](https://i.imgur.com/4ulHGXO.png)

These are all of the *signals* that a button can emit. The one we're interested in is `pressed()`, which is emitted when, you guessed it, the button is pressed. Select it, and click Connect at the bottom to open the connection dialog.

![connection](https://i.imgur.com/Pt80eHK.png)

Find the label in the node tree, select it, and click Connect again to create the connection. This should immediately take you to the GDScript editor, where a new function has been added:

![new function](https://i.imgur.com/ZIhhXZk.png)

This is the function that is connected to the button's signal. We want the text to change once it receives the signal, so replace the `pass` statement with a statement that sets the text to whatever you'd like. Run the scene, click the button, and the text should change!

![changed](https://i.imgur.com/nQgOniP.png)

In the next lesson, we will start moving our elements around and working with vectors, and taking in input from the keyboard.

## <a name="Homework">Homework</a>

Using the Lesson 2 template provided, create a scene where clicking the button increments a counter starting at zero. You'll want to use a variable for this.

## <a name="Challenges">Challenges</a>

* Duplicate the button, keeping it within the HBoxContainer (just for aesthetics) Rig the second button to decrement the counter.
* Once the counter reaches a certain amount, change the text of the buttons. I've left a hint in the comments of the label's script, so don't forget to read there.