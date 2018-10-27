<p>
<h1 align=center><strong>Rubeus: Awerere Physics Engine</strong></h1>
<p/>

<p align=center>
Created by SDSLabs with :heart:
</p>

(_pronounced as 'auror'_)

Awerere is a homegrown physics engine under active development, being made to work specifically with Rubeus and the RML(Rubeus Maths Library) library.

Usage in C++:
* Each game object has a `collider` object attached to it. This `collider` class is accessible in the `Rubeus::Awerere` namespace. Awerere keeps track of all colliders initialised and it is currently designed to update the collision status of each object per frame. However, the broad phase algorithm is currently under development.

* Shapes supported by Awerere:
  * Spheres/circles
    * Defined by center position and radius value
  * Axis aligned bounding boxes/rectangles
    * Defined by lower left corner position and an upper right corner position
  * Fixed planes
    * Defined by a normal vector and a point on the plane

Awerere can handle all permutations of collisions amongst all pairs consisting of the above-mentioned shapes.

## Contributor's Guide

Awerere's Collision Engine uses a grid based collision detection algorithm that works in O(n^2) but offers more speed when compared to the naive O(n^2) way to checking collision with every other object in the 2D world.

The engine assumes the world covered by a grid of cells and maintains a string containing binary values for each object of whether that object falls in the region covered by that particular cell. These strings are then logically ORed (boolean algebra) to find whether there is any chance of a collision between objects lying in different cells.

If the OR operations return true (i.e. any non-zero value), then the collision is absolutely calculated and a hit event is generated.

These hit events are then evaluated during the rest of the update loop.
