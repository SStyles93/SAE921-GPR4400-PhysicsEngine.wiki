# BinarySpacePartitioning
The Binary Space Partitioning (BSP) is used to optimise the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine) calculations by reducing the [Collision](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Collider) check between [Rigidbodies](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody)

##Content
### Constructor & Destructor
``BinarySpacePartitioning(float, float, int)``: Takes two floats (SizeX and SizeY) and an int (divisionFactor) to define areas.  
``BinarySpacePartitioning(Vector2, int)``: A [Vector2](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Vector2) (Size) and an int (divisionFactor) to define areas.  
``BinarySpacePartitioning()``: Default constructor.  
``~BinarySpacePartitioning()``: Default destructor.  
### Methods
``AssignId(Rigidbody*)``: Assigns an ID (int) to the given [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) according to its place in space.  