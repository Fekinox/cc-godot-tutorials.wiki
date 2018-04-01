### Table of Contents
* [Basic vector math](#bvm)
  * [Vectors](#vectors)
  * [Basic vector operations](#bvops)
* [More advanced stuff](#mas)
  * [Dot products](#dots)
  * [Normals and Planes](#norms)
  * [Separating Axis Theorem](#sat)
  * [Cross products](#crosses)
* [Matrices](#matrices)
  * we'll cross that bridge once we get there!

# <a name="bvm">Basic vector math</a>
## <a name="vectors">Vectors</a>

A **vector** in this context is a mathematical object with a magnitude and a direction. Vectors are used extensively in Godot  to represent various things. For example, the position of an element in 2D space is usually described in terms of two coordinates: a horizontal axis (x) and a vertical axis (y). We can store this information as a vector `Vector2(x, y)` that represents the point's distance from the origin point, (0, 0). (Remember, up is usually *negative* when working with computer graphics!) 

![vector](https://i.imgur.com/MB8B0dz.png)

Vectors can represent more than just positions: they can be used to define directions, distances, planes, and motion.

## <a name="bvops">Basic vector operations</a>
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
* `vector.normalized()` returns the vec;'tor normalized.
* `vector.rotated(angle)` returns the vector rotated clockwise by an angle (in radians)

# <a name="mas">More advanced stuff</a>

## <a name="dots>Dot products</a>

A handy value that can be calculated between two vectors is the **dot product.** The dot product, denoted a·b, is the sum of the products of the components of each vector. For example, the dot product of vectors (4,1) and (2,-3) is 4*2 + 1*(-3) = 5. Another name you'll hear for the dot product is the 'scalar product' (this will be relevant later) In GDScript, dot products can be calculated using `v.dot(vector)`.

Geometrically, the dot product is also equal to the product of the magnitudes of the vectors and the cosine of the angle between them. This leads to a handy set of identities:
* a·a is equal to the magnitude of the vector squared. This is pretty obvious if you calculate it yourself, but it also checks out if you use the geometric definition: |a||a|cos(0). cos(0) is just 1, so you're left with |a|^2. 
* If b is a unit vector, then a·b is equal to |a|cos(angle). This is what's known as a *scalar projection,* and it is probably easier to explain as a visual:

   ![scalarprojection](https://i.imgur.com/HuLaSDL.png)

   As you can see, the scalar projection effectively 'flattens' vector a onto vector b. In this case, b is not a unit vector, so we must divide a·b by the magnitude of b to get |a|cos(angle). We can then multiply this by the unit vector in the direction of b to obtain the projection vector we want. We could also simplify this as (a·b)/(b·b) * b.

* If the angle between a and b is acute (between 0 and 90 degrees / 0 and pi/2 radians), then a·b is positive. If the angle is a right angle (90 degrees / pi/2 radians), then a·b is zero. If the angle between a and b is obtuse (between 90 and 180 degrees / pi/2 and pi radians), then a·b is negative.

## <a name="norms">Normals and Planes</a>

To describe surfaces in some geometric space, we use **planes.** In 2D space, a 'plane' is a straight line, and in 3D space, a plane is a square surface. The surface of any n-dimensional object can be described in terms of n-1-dimensional planes.

Planes can be defined using **normals,** perpendicular lines that point 'outside' of the surface.

![normals](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a5/Normal_vectors2.svg/300px-Normal_vectors2.svg.png)

(image courtesy of Wikipedia)

Normals are needed for various situations, such as lighting, collision detection, and movement.

## <a name="refslide">Reflection Vectors</a>

Let's say that we have a ball (with trajectory v) that's about to collide with a plane (defined by normal n). We want the ball to bounce away from the plane once it lands. How do we calculate that?

![reflect1](https://i.imgur.com/wmINSNX.png)

We can break the trajectory down into two components- a component that is *parallel* to the plane, and one that is *perpendicular.* Or, in other terms, a parallel component with a magnitude of |v|sin(angle), and a perpendicular component with a magnitude of |v|cos(angle). The perpendicular component is easy- that's just the dot product of the normal and vector, multiplied by the normal. The parallel component can be quickly derived from that by just subtracting the perpendicular vector from the trajectory.

![reflect2](https://i.imgur.com/ENEbG9t.png)

v(perpendicular) = (v·n)n
v(parallel) = v - (v·n)n

Now, we want our reflected vector to go the same direction *parallel* to the plane, but in the opposite direction *perpendicular* to the plane. We can just negate the perpendicular vector and combine that with the parallel vector to obtain our final reflection.

!(reflect3](https://i.imgur.com/BtotB43.png)

v' = v(parallel) - v(perpendicular)
v' = v - (v·n)n - (v·n)n
v' = v - 2(v·n)n

This is how the GDScript function `v.reflect(normal)` works. 

## <a name="sat>Separating Axis Theorem</a>

TBD.

## <a name="crosses">Cross product</a>

Another way to multiply vectors is via the **cross product.** The cross product, denoted a×b, returns a *vector* that is perpendicular to a and b. Take note of that- the dot product returns a *scalar,* but the cross product returns a *vector.* The two are not to be confused! The cross product is also only relevant for 3D vectors- it is unneccesary for plain 2D vectors.

The resulting magnitude of the cross product is equal to |a||b|sin(angle). This means that the cross product of a vector with another vector pointing in the same direction is undefined- the cross product requires two vectors pointing in different directions. The cross product is also non-commutative- that is, a×b is not the same as b×a.

Algebraically, defining the cross product is fairly involved, requiring some knowledge of matrices (which we will get to later) For now, given a×b = c, you can find the components of c like so:

c.x = a.y*b.z - a.z*b.y (remember this via the mnemonic "xyzzy"; x = yz - zy)
c.y = a.z*b.x - a.x*b.z
c.z = a.x*b.y - a.y*b.x

GDScript provides a helper function `v.cross(vector)` to compute this.

Cross products are handy for quickly obtaining normals. Let's say that you have some 3D model, composed of a bunch of triangles, and you need their normals for calculating lighting or collision detection or something. You can take the cross product of two sides of each triangle, which will return a vector that points outward.

Cross products are also used to help with orienting cameras. Cameras effectively describe an entirely new coordinate system- a system relative to the camera. Only giving the direction that the camera is pointing is not enough information; we need to also declare a vector pointing to the side. If the camera's direction represents the z axis, then this vector represents the x axis. We can find the missing y axis by simply calculating the cross product between the direction and the side vectors.

How can we determine the direction of the cross product? We can use what's known as the *right hand rule.* Hold your hand out, point your index finger forward, your middle finger to the side, and your thumb upward- your index finger points to a, your middle finger points to b, and your thumb points to a×b. You can also think of it this way: if b is oriented relatively counterclockwise to a, then a×b points up; otherwise, it points downward.