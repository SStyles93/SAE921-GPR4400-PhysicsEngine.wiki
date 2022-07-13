# PhysicsEngine
This class is used to calculate all the physical interactions.

## How to use
In order to use the engine, you will have to use ``RegisterRigidbody()`` so that the given [Rigidbodies](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) get contained and used by the engine during it's ``PhysicsUpdate()``.  
To remove a [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) from the engine and stop it from being updated in the ``PhysisUpdate()`` you can use ``RemoveRigidbody()``.  

To apply forces to all the [Rigidbodies](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) contained in the engine you can use ``AddForce()``.  

To reduce the amount of [Collision](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Collider) checks you can use the [BinarySpacePartitioning](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/BinarySpacePartitioning)(BSP) by instantiating it in the [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World) and using  
``SetBSP()`` to register the BSP in the Engine.  

## Content
### Constructor & Destructor
Default
### Public Methods
``PhysicsUpdate(float)``: Updates all the elements contained in the PhysicsEngine, takes a deltaTime (float) as parameter.   
``CheckCollisions(Rigidbody*)``: Checks for collisions.  
``SolveCollision(Rigidbody*, Rigidbody*)``: Solves the collisions between two [Rigidbodies](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody).  
``SolveMTV(Rigidbody*, Rigidbody*, Vector2&)``: Solves the overlapping of two obejcts by defining a new position for each.  

``RegisterRigidbody(Rigidbody*)``: Registers a given [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) to the PhysicsEngine.  
``RemoveRigidbody(Rigidbody*)``: Removes a given [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) from the PhysicsEngine.  

``AddForce(Vector2*)``: Adds a forces to apply to all elements of the [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody).  
``SetGravity(Vector2)``: Sets the gravity of the PhysicsEngine.  
``SetGravity(float)``: Sets the gravity of the PhysicsEngine.  

``SetBSP(BinarySpacePartitioning)``: Sets the [BinarySpacePartitioning](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/BinarySpacePartitioning) member of the PhysicsEngine.  

``Clear()``: Removes all rigidbodies.  

``GetGravtiy()``: Gets the Grativy.  

### Private Methods
``AddCollision(Rigidbody*, Rigidbody*)``: Method to Add a collision to a list of collisions.  
``CheckCollisionDone(Rigidbody*, Rigidbody*)``: Checks in the collision list if the collision was done or not.  
``ClearCollisions()``: Clears the collision list.  