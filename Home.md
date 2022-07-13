# SAE921-GPR4400-PhysicsEngine

This is a project intended to learn and practice C++ by creating a [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine).

## How to use it
In order to use and test this physics engine, you have to instantiate a [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World) in the [main](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/main).  

The **Init()** method from the [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World) will initialise the SFML Window.  
The **CheckEvents()** will wait for user input. If anything related to the user has to be changes it will be in that method.  
The **FixedUpdate()** will call the **PhysicsUpdate()** of the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine)  
The **Update()** will clear the SFML::Window and call the **draw** method on all [Entities](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Entity)  

Note:  In the current state, the left mouse button is used to instantiate a Sphere and the right mouse button for a Box.  
The Keys [W][A][S][D] are used to apply forces to all Kinematic elements in the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine), respectively to their position.
[Space] is used to change the Kinematic state of all currently instantiated [Entities](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Entity)'s [Rigidbodies](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody).  
[Del] is used to delete all [Entitites](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Entity).  
[1] is used to add -1 gravtity on the Y axis.  
[2] is used to add +1 gravtity on the Y axis.  

## Classes
[BinarySpacePartitioning](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/BinarySpacePartitioning)  
[BoxCollider](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/BoxCollider)  
[Collider](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Collider)  
[Entity](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Entity)  
[Matrix](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Matrix)  
[PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine)  
[Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody)  
[SfmlUtilities](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/SfmlUtilities)  
[SphereCollider](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/SphereCollider)  
[Vector2](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Vector2)  
[World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World)  
[main](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/main)  