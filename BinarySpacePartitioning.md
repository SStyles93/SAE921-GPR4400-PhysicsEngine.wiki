# BinarySpacePartitioning
The Binary Space Partitioning (BSP) is used to optimise the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine) calculations by reducing the [Collision](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Collider) check between [Rigidbodies](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody)

## How to use it
In order to use this BSP you will first have to instantiate a [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World) in the [main](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/main), then instantiate a [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine) and use its ``SetBSP()`` method to give the newly created BSP to the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine).  
After that, the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine) will take care of using it in the good place in order to reduce the cost of [collision](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Collider) checks.  

## Content
### Constructor & Destructor
``BinarySpacePartitioning(float, float, int)``: Takes two floats (SizeX and SizeY) and an int (divisionFactor) to define areas.  
``BinarySpacePartitioning(Vector2, int)``: A [Vector2](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Vector2) (Size) and an int (divisionFactor) to define areas.  
``BinarySpacePartitioning()``: Default constructor.  
``~BinarySpacePartitioning()``: Default destructor.  
### Methods
``AssignId(Rigidbody*)``: Assigns an ID (int) to the given [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) according to its place in space.  