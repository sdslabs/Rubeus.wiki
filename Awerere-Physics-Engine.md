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