# BoxCollider
This class is used to create a BoxCollider and deal with collisions.
It is derived from the [Collider](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Collider) class.

## Content
### Constructor & Destructor
``BoxCollider(Vector2, float)``: Takes as arguments a center ([Vector2](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Vector2)) and a size (float).  
``~BoxCollider()``: default destructor.  

### Methods
``GetCenter()``: Gets the center of the BoxCollider ([Vector2](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Vector2)).  
``SetCenter(const Vector2&) override``: overrides the base method from [Collider](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Collider). Sets the center of the BoxCollider.  

``IsOverlappingBox(BoxCollider*, BoxCollider*, Vector2&)``: Checks if two BoxColliders are ovelapping.  
``IsOverlappingSphere(BoxCollider*, SphereCollider*, Vector2&)``: Checks if a BoxCollider and a [SphereCollider](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/SphereCollider) are overlapping.  