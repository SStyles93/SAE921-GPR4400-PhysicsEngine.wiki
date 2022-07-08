# SphereCollider
This is the class used to create a SphereCollider and deal collisions.  
It is derived from the [Collider](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Collider) class.  
## Content
### Constructor & Destructor
``SphereCollider(Vector2, float)``: Creates a SphereCollider with a center ([Vector2](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Vector2)) and a radius (float).  
Default Destructor.  
### Methods
``GetCenter()``: returns the center of the SphereCollider.  
``SetCenter(const Vector2&)``: Sets the center of the SphereCollider to the given [Vector2](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Vector2).  
``IsOverlappingSphere(SphereCollider*, SphereCollider*, Vector2&)``: Checks if two SphereColliders are colliding and returns a value for the MTV solver.  