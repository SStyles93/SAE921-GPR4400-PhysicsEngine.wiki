# Rigidbody
This is the class responsible for the creation of a physical body.
## Content
### Constructor & Destructor
Default
### Methods
``GetAcceleration()``: Gets the Acceleration of the Rigidbody.  
``Vector2& GetForce()``: Gets the Force of the Rigidbody.  
``GetPosition()``: Gets the Position of the Rigidbody.  
``GetRotation()``: Gets the Rotation of the Rigidbody.  
``GetVelocity()``: Gets the Velocity of the Rigidbody.  
``GetMass()``: Gets the Mass of the Rigidbody.  
``GetGravityScale()``: Gets the GravityScale of the Rigidbody.  
``GetSphereCollider()``: Gets the SphereCollider of the Rigidbody.  

``SetAcceleration(const Vector2&)``: Sets the Acceleration of the Rigidbody.  
``SetForce(const Vector2&)``: Sets the Force of the Rigidbody.  
``SetPosition(const Vector2&)``: Sets the Position of the Rigidbody.  
``SetRotation(const Vector2&)``: Sets the Rotation of the Rigidbody.  
``SetVelocity(const Vector2&)``: Sets the Velocity of the Rigidbody.  
``SetGravityScale(const float&)``: Sets the GravityScale of the Rigidbody.  
``SetMass(const float&)``: Sets the Mass of the Rigidbody.  
``SetSphereCollider(std::unique_ptr<SphereCollider>)``: Sets the [SphereCollider](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/SphereCollider) of the Rigidbody.  
``IsKinematic(bool)``: Sets the state of the Rigidbody (false = static)