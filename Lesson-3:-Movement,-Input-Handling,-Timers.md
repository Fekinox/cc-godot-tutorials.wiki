### Table of Contents
* [Mathematics review](#math)
* [Movement](#movement)
* [Input Handling](#input)
* [Input Map](#map)
* [Mouse Input](#inputevent)
* [Timers](#timers)
* [Homework](#homework)
* [Challenges](#challenges)

## <a name="math">Mathematics Review</a>
Before we dive into movement and input, let's do a brief review of some math concepts. If you feel you know this stuff, feel free to skip on ahead to [the next section.](#movement)

### Vectors
A **vector** in this context is a mathematical object with a magnitude and a direction. Vectors are used extensively in Godot  to represent various things. For example, the position of an element in 2D space is usually described in terms of two coordinates: a horizontal axis (x) and a vertical axis (y). We can store this information as a vector `Vector2(x, y)` that represents the point's distance from the origin point, (0, 0). (Remember, up is usually *negative* when working with computer graphics!) 

![vector](https://i.imgur.com/MB8B0dz.png)

Vectors can represent more than just positions: they can be used to define directions, distances, planes, and motion.

### Basic vector operations
Vectors are usually described in terms of their components- that is, the length in the x-axis and the height in the y-axis- but it may also be convenient to describe them in terms of a magnitude and a direction. It's fairly trivial to go back and forth between the two:

**Magnitude & Direction -> Components**
* x-component: `length * cos(angle)`
* y-component: `length * sin(angle)`

**Components -> Magnitude & Direction**
* Magnitude: `sqrt(x*x + y*y)`
* Angle: `atan(y/x)` or `atan2(y/x)`

About angles for a moment. Angles in Godot are expressed in terms of radians: the ratio of the arc that an angle subtends to the circumference of the circle. One radian is equal to 180/pi degrees, or approximately 57.296. Godot allows easy transfer to and from radians with the `deg2rad()` and `rad2deg()` functions.

![radiandefinition](https://i.imgur.com/rL89NRw.png)

Vectors can be added together by simply adding their components. Graphically, think of this as connecting the vectors from tail to tip. Note how A + B is the same as B + A.

![addition](https://i.imgur.com/QOKn06P.png)

Vectors can be scaled uniformly by multiplying them by a scalar value (in other words, a not-vector)

![scaling](https://i.imgur.com/8Id0nBQ.png)

Vectors can also be subtracted from each other. This allows for a neat trick to find the vector from point A to point B: simply subtract vector B from vector A.

![subtraction](https://i.imgur.com/JHuSfCY.png)

Often, we will work with unit vectors. Unit vectors are simply vectors with a magnitude of 1, and they're used to represent some arbitrary direction in space. We can convert any vector into a unit vector with the same direction by simply dividing it by its magnitude. This process is called **normalization.**

A list of utilities Godot provides for working with vectors:
* `vector.x` returns the x-component of a vector.
* `vector.y` returns the y-component of a vector.
* `vector.length()` returns the magnitude of a vector. 
* `vector.angle()` returns the angle of the vector in radians. For those with some programming experience, do note that this differs from the `atan2(y,x)` function in many programming languages. `atan2()` returns the *counterclockwise* angle between the vector and the reference vector (1, 0), whereas Godot's `vector.angle()` returns the *clockwise* angle between the vector and the reference (0, 1).
* `vector.angle_to(vec)` returns the angle in radians between two vectors.
* `vector.normalized()` returns the vector normalized.
* `vector.rotated(angle)` returns the vector rotated clockwise by an angle (in radians)
More vector stuff will probably be tossed in a separate addendum, which will be referred to in later lessons.

## <a name="Movement">Movement</a>

Now let's work with movement! Create a fresh project, add a Sprite, and attach a script to it.

We're going to use a brand new function: `_process().` Consider this the 'game loop' function: it is run every time a *frame is drawn,* and the `delta` argument in the function is the time elapsed (in seconds) since the previous call to `_process()`. This ensures that the speed of the game remains consistent, even on lower-end computers that struggle to maintain a high FPS- the `delta` argument just increases to compensate.

There is another processing function you can use, `_physics_process()`. This function is called before the Godot engine *processes physics,* and it is called at fixed time intervals (by default, 60 times a second) This is more useful for things that must be run before physics is computed, such as controlling the character.

For now, let's just stick with our `_physics_process()` function. Let's say we want our sprite to move at a velocity of 50 pixels per second to the right. That can be accomplished easily by modifying the `position` property of the sprite. The velocity is a *vector* quantity, that is, it has a magnitude of 50 and it is pointing rightward. So we can pretty nicely represent that as `Vector(50, 0)`. Then all we have to do is add that `Vector(50, 0)` to the position of the sprite and we're done, right?

![firstmistake](https://i.imgur.com/jys1BBf.png)

...nope! Something clearly went wrong- instead of smoothly scrolling across the screen, the sprite instantly jets out of sight. What did we do wrong here?

Remember that the `_physics_process()` and `_process()` functions are called up to sixty times *per second.* We obviously didn't intend for our sprite to move 50 pixels every single frame, so this is where we'll have to bring in the `delta` argument. We want to move at 50 pixels per second, and so we must multiply it by the length of time elapsed to get the true displacement, which we can then add normally.

![muchbetter](https://i.imgur.com/IXafJRN.png)

Now with this, the sprite should slowly move across the screen.

What if we wanted the sprite to move in an arbitrary direction? That can be done by simply taking that vector and rotating it using `v.rotated()`.

![rotation](https://i.imgur.com/ZGfu3HF.png)

Now, how about giving our sprite a gradual acceleraton of 100 p/s^2? For that we'll need to add some variables: `accel` for the magnitude of the acceleration, and a `vel` vector to determine the velocity. Acceleration is a vector just like velocity, and if we multiply it by the elapsed time, we can find the change in velocity over that interval of time. We can then add that to the velocity vector to obtain a new velocity, which we can then multiply by time and add to the position.

Do note that I declare the acceleration vector slightly differently. Instead of starting with `Vector2(x, y)`, I instead take some unit vector pointing in the direction I want, and multiply that by the magnitude of acceleration to get a new vector. This alternate method of declaring vectors can be pretty handy in certain cases.

![acceleration](https://i.imgur.com/3yonT7g.png)

## <a name="input">Input</a>

Well, that's boring. Three lessons in and the most interactivity we have learned is clicking on some buttons. What gives? It's about time we learn about how to make our game react to our keyboard input.

Let's split velocity into its two components- speed and direction. The speed can remain as some value (let's say 100 pixels per second) and the direction is what we'll manipulate in the program to cause the sprite to move based on player input.

![basicmovement](https://i.imgur.com/uXdPTlq.png)

Many input commands can be found in the Input class (searchable in the docs) The specific function we will use is `Input.is_key_pressed()`, which takes a key's scancode and returns true if that key is currently pressed. The scancodes we will use for now are `KEY_LEFT`, `KEY_RIGHT`, `KEY_UP`, and `KEY_DOWN`, but you are free to look inside the @GlobalScope class to see full documentation of each scancode, if you wish. The names are usually pretty self-explanatory.

![keycodes](https://i.imgur.com/Y2IuHmQ.png)

Now here's a quick tip. Let's look at how movement should work horizontally. If we don't press left or right, then the sprite stays still. If we press left, the sprite moves left, and if we press right, the sprite moves right. But if we press both, the sprite again stays still. A very convenient way to optimize all those cases into one expression is to convert the Boolean values from the input checking functions into integers, and then combine them like so.

![expressions](https://i.imgur.com/K7F7c9a.png)

This works out very nicely. If left and right are not pressed, the value of `move_horiz` is 0 - 0 = 0. Holding left makes the value 0 - 1 = -1 (that is, the leftwards direction), and holding right makes the value 1 - 0 = 1 (the rightwards direction). But holding *both* down will return 1 - 1 = 0, resulting in no movement. And the same applies to up and down, or any other pair of mutually exclusive keys you may use.

With these values, we can then declare a Vector2 to represent the input direction and set its components equal to these values we have.

![dirvector](https://i.imgur.com/TQnINzP.png)

Why the `.normalized()`? It's just to ensure that the magnitude of the direction vector remains the same. If, say, right and down were held at the same time, the magnitude of the vector would increase by a factor of 1.41421... which is no good!

## <a name="map">Input Mapping</a>

Movement using the arrow keys is nice, but what if we *also* wanted to move using W, A, S, and D? We can do that by using the Boolean or (||) to combine the results of two input checks.

![twoinputs](https://i.imgur.com/NEgGWLl.png)

At a scale this small, this is okay, but with larger projects, this method of input checking becomes messy and hard to manage. What if you need to modify keybinds for multiple objects? Or check for even more keys than just those eight? What if the player wants to change the controls while the game is running? What if we want to port a game to a different device, that may have a different key setup?

This is where the Input Map becomes a tremendous help. The Input Map is a project-wide list of actions associated with keys that the Godot engine can detect and react to. It can be found by clicking Project Settings, and clicking the Input Map tab.

![inputmap](https://i.imgur.com/EEaLyPi.png)

There are some actions already defined here, but we can add our own as well. Using the bar at the top of the Input Map menu, create four input actions with easy to remember names- `k_left`, `k_up`, `k_right`, and `k_down`. To assign keys to these new actions, we can click the plus sign next to the action's name, and clicking Key in the drop down. Then press the key you want assigned to that action in the prompt to connect it to that action.

Repeat this process as much as you'd like.

![commands](https://i.imgur.com/qvY22BO.png)

What do we do with these actions? Well, instead of using `Input.is_key_pressed()` to detect input, we can instead use `Input.is_action_pressed()` with the names of our actions to save us boatloads of computer ink.

![actiondetection](https://i.imgur.com/2rpmaX6.png)

The nice thing about using actions is that we can use a couple unique functions for them: `is_action_just_pressed()` and `is_action_just_released()`. These functions return true in the *exact frame* that a key is pressed or released, and are false otherwise. Let's say you want to map the escape key to open and close the pause menu- if we use `is_action_pressed()`, we have to press escape for no longer than a *sixtieth of a second* or the pause menu will be opened and closed multiple times in a single frame. But using `is_action_just_pressed` will only return true on the frame that counts. `is_action_pressed()` is a bit of a misleading name- think of it as `is_action_held()`.

## <a name="inputevent">Input Events and Mouse Input</a>

An alternate method of input detection makes use of the `_input(event)` function that all Nodes inherit. `_input(event)` processes *events,* single input operations like moving the mouse, pressing a key or a joystick, or triggering some action. Events are propagated throughout the entire scene hierarchy of a game until they find a node that can handle them, after which they won't propagate any further.

Typical event processing code looks like so:

![eventcode](https://i.imgur.com/xeR8Qdh.png)

(`is` is just a fancy keyword for `==`. Likewise `and`, `or`, and `not` are all English versions of `&&`, `||`, and `!`, respectively.)

Any given event is processed in this order:
* The event is first given to the 'root' node, the Viewport. As it doesn't do anything on its own, it passes the event onto its children
* First, it is sent to any node that has `_input(ev)` defined, and has not disabled input processing via `set_process_input()`.
* Then, it is sent to the GUI (Control nodes, which include buttons, panels, labels, and menus) and the engine will check what Control nodes can react to it.
* If the GUI hasn't consumed the event, then it is sent to any node that has `_unhandled_input()` defined. This is handy for gameplay events that need to be intercepted by the GUI.
* If no object has consumed the event and a 3D Camera is assigned to the viewport, then it will cast a ray into the world from the camera, calling the `_input_event()` function on all CollisionObjects intersected by the ray.
* Finally, once it has passed through every node in the Viewport's hierarchy, it is passed on to the next Viewport, otherwise it is ignored.

More of this will be relevant in later lessons, so if it's too much to bear, then don't worry.

Anyway, let's use events to make our sprite snap to our mouse cursor. The type of event we want is an `InputEventMouse.` The only property we're really looking for is the position of the mouse cursor. We can access the position of the cursor by extracting its position property (`event.position`) and then setting the sprite's position equal to that.

![mouseinput](https://i.imgur.com/HbhWt5T.png)

Quick tip: an alternate way to obtain the mouse position without the use of events is by asking the Viewport directly, by doing `get_viewport().get_mouse_position()`.

What about only moving the sprite to the cursor once we click, without dragging? We'll need a bit more information, so let's change our `InputEventMouse` to an `InputEventMouseButton.` We want to check if the mouse button is the left button, so we check for it by testing its `button_index` property:

![button_index](https://i.imgur.com/eqNb3Y8.png)

Now, to check whether the mouse event is a repeated one (caused by, for example, holding the mouse button down) we'll need a couple variables: `is_pressed` to keep track of the pressed state and `echo` to determine whether the left mouse button was pressed in a previous event. `echo` should only be true if the current press state is the same as the event's, and false otherwise- we can represent this by checking if the events are equal. `is_pressed` is then just set equal to `e.pressed.` Now, to check for mouse click events without echo, we can again combine the expressions into one using `and`.

![echocheck](https://i.imgur.com/oYh8Vmn.png)

Whether you prefer this method of input checking over using `Input` functions is entirely up to you.

## <a name="timers">Timers</a>

Let's veer off course a bit to examine how nodes can easily abstract away repeated patterns in programming.

Let's say that every second or so, we want a sprite to move 50 pixels right. We can do this by declaring a `time` variable and adding the `delta` parameter in `_process()` to it every frame to keep track of the time. Whenever the elapsed time exceeds 1 second, we want the position to update and for our timer to reset.

![crudetimer](https://i.imgur.com/zPsxqgx.png)

This works perfectly well for this dead-simple case. But if we had a sprite that kept track of multiple timers at once, then the node's script will quickly bloat up with variables and timer-checking boilerplate. Not good.

Luckily, we can create a node to encapsulate this behavior, so we don't need the Sprite to worry about it. Add a plain node as a child to our sprite, name it "Timer,' and give it a script.

When the time limit reaches some set amount (for now, one second) we want our Timer to emit some kind of signal to indicate to other nodes that the timer finished. its If you haven't tried the challenge in the last lesson, you know that you can declare a signal using `signal signal_name` and then emit it later on with `emit_signal("signal_name")` Let's do exactly that- let's give this node a signal, `timeout`. The code in `_process()` should look something like this:

![timer](https://i.imgur.com/5fwL4cw.png)

Notice how, aside from the signal commands, this looks exactly like the bit of code I've shown earlier.

Now we want our sprite to be able to react to these commands. This can be done by connecting the Timer's timeout signal to some function in the sprite that will move the object. If we run the scene, it should return the same result as before: a sprite moving a fixed distance every second.

Lo and behold, we just defined the Timer node! The Timer node is part of the default set of nodes that emits a signal after some amount of time has passed. Instead of hacking together our own Timer, we could have instead added a Timer to our sprite, enabled its Autostart flag in the inspector, and connected its `timeout()` signal to the sprite.

Timers also come with some other neat features:
* The One Shot flag stops the timer once it reaches 0. This is useful if you don't want the timer to loop indefinitely.
* The timer can be started and stopped using, well... `start()` and `stop()`.
* The timer's wait time (in seconds) can be modified.
* The timer can use either idle processing or physics processing to track time.

This is what makes Godot very powerful- we can easily encapsulate patterns in game development within nodes, which we can then easily reason with and manipulate. It's a lot easier to work with collections of atomic, distinct nodes than one huge monolith of a node that handles everything.

## <a name="homework">Homework</a>
Create a scene with a single sprite in which you can do the following:
* Move the sprite around using W, A, S, and D. Make sure diagonal movement is not faster than lateral movement!
* Rotate the sprite using Q and E. You should know the property you need to manipulate- if you don't know, find it in the Inspector.

## <a name="challenges">Challenges</a>
* Create a scene where a sprite moves in a circle around the center of the screen. Some hints: use `get_viewport_rect().size/2` to get the center of the screen. The coordinates of a point on a circle (in Godot's funky maths system) are equal to (sin(angle), cos(angle)).
* Create a scene just like the homework, but with tank controls instead. That is, use A and D to rotate the sprite, W to move forward, and S to go backward.
* Create a scene where a sprite slowly, ever so slowly, creeps towards your mouse cursor...
* Instead of the smooth movements in the examples above, let's try a bit more janky movement. Create a scene where a sprite moves around in a square grid. `is_action_just_pressed()` will be most helpful here.

Next lesson, we will cover collision detection, raycasting, reacting to collisions, and the three types of collision hitboxes: Areas, StaticBodies, and KinematicBodies!