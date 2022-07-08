# Rigidbody
This is the class responsible for the creation of a physical body.

## How to use
In order to create a Rigidbody you will have to use:  
``std::unique_ptr<Rigidbody> rigidbodyName = std::make_unique<Rigidbody>();``  

Otherwise you can create one with the [Entity](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Entity) constructors with:  
``std::make_unique<Rigidbody>()`` as a parameter.  

Note that the Rigidbodies are ``std::unique_ptr``'s because we want them to be deleted if the [entities](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Entity) are destroyed

## Content
### Constructor & Destructor
Default
### Methods
``GetAcceleration()``: Gets the Acceleration of the Rigidbody.  
``GetForce()``: Gets the Force of the Rigidbody.  
``GetPosition()``: Gets the Position of the Rigidbody.  
``GetRotation()``: Gets the Rotation of the Rigidbody.  
``GetVelocity()``: Gets the Velocity of the Rigidbody.  
``GetMass()``: Gets the Mass of the Rigidbody.  
``GetGravityScale()``: Gets the GravityScale of the Rigidbody.  
``GetCollider()``: Gets the Collider of the Rigidbody.  
``GetBounciness()``: Gets the bounciness of the Rigidbody.  
``GetId()``: Gets the ID of the Rigidbody (used in the [Binary Space Partinioning](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/BinarySpacePartitioning) (BSP)).  
``IsStatic``: Gets the Kinematic state of the Rigidbody.  

``AddForce(const Vector2&)``: Adds a given force to Rigidbody.  
``IsKinematic(bool)``: Sets the kinematic state of the Rigidbody (false = static).  
``SetAcceleration(const Vector2&)``: Sets the Acceleration of the Rigidbody.  
``SetBounciness(const float&)``: Sets the bounciness of the Rigidbody.  
``SetCollider(std::unique_ptr<Collider>)``: Sets the [Collider](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Collider) of the Rigidbody.  
``SetForce(const Vector2&)``: Sets the Force of the Rigidbody.  
``SetGravityScale(const float&)``: Sets the GravityScale of the Rigidbody.  
``SetId(int)``: Sets the collision ID for the [BSP](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/BinarySpacePartitioning).  
``SetMass(const float&)``: Sets the Mass of the Rigidbody.  
``SetPosition(const Vector2&)``: Sets the Position of the Rigidbody.  
``SetRotation(const Vector2&)``: Sets the Rotation of the Rigidbody.  
``SetVelocity(const Vector2&)``: Sets the Velocity of the Rigidbody.  