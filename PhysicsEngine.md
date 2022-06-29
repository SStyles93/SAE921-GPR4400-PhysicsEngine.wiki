# PhysicsEngine
This class is used to create the physics engine, it is used to calculate all the physical interactions.
## Content
### Constructor & Destructor
Default
### Public Methods
``PhysicsUpdate(float deltaTime)``: Updates all the elements contained in the PhysicsEngine.   
``SolveCollision(Rigidbody*, Rigidbody*)``: Solves the collisions between two [Rigidbodies](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody).  
``CheckCollisions(Rigidbody*)``: Checks for collisions.  
``SolveMTV(Rigidbody*, Rigidbody*, Vector2&)``: Solves the overlapping of two obejcts by defining a new position for each.  
``RegisterRigidbody(Rigidbody* rigidbody)``: Registers a given [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) to the PhysicsEngine.  
``RemoveRigidbody(Rigidbody* rigidbody)``: Removes a given [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) from the PhysicsEngine.  
``AddForce(Vector2* force)``: Adds a forces to apply to all elements of the [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody).  
### Private Methods
``AddCollision(Rigidbody*, Rigidbody*)``: Method to Add a collision to a list of collisions.  
``CheckCollisionDone(Rigidbody*, Rigidbody*)``: Checks in the collision list if the collision was done or not.  
``ClearCollisions()``: Clears the collision list.  