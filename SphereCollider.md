# SphereCollider
This is the class used to create a SphereCollider, it is derived from the Collider class.  
## Content
### Constructor & Destructor
``SphereCollider(Vector2, float)``: Creates a SphereCollider with a center (Vector2) and a radius (float).  
Default Destructor.  
### Methods
``GetCenter()``: returns the center of the SphereCollider.  
``SetCenter(const Vector2&)``: Sets the center of the SphereCollider to the given Vector2.  
``IsOverlappingSphere(SphereCollider*, SphereCollider*, Vector2&)``: Checks if two SphereColliders are colliding and returns a value for the MTV solver.  