# Entity

This is the classe used to create objects (entities)

## Content
### Constructors & Destructor
``Entity(Drawable)``: The basic constructor to draw an Entity.  
``Entity(Drawable, Rigidbody)``: The constructor used to create a drawable Entity with a physical body.  
### Methods  
``GetRigidbody()``: returns the [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) of the Entity.  
``Update(RenderWindow)``: Updates the Entity's component.  
``draw(RenderTarget, RenderStates)``: overrides the drawing method from Sfml.  
