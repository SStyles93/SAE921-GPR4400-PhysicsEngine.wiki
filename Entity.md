# Entity

This is the classe used to create objects (entities).  

Note: This class inherits from SFML (sf::Drawable and sf::Transformable) for visualisation purposes.  

## How to use

In order to use entities, you have to Instanciate it in the [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World), to do so there a different constructors:  
``std::unique_ptr<Entity> entity1`` will declare an Entity. Then you have to use one of the constructors according to what you want to do.  
Ex:  
For an entity you want to draw (only):  
``std::unique_ptr<Entity> entity1 = std::make_unique<Entity>(std::make_unique<sf::Shape>(shape))``.  
For an entity you want to draw and make physics collisions:  
``std::unique_ptr<Entity> entity1 = std::make_unique<Entity>(std::make_unique<sf::Shape>(shape), std::make_unique<Rigidbody>());``.  

For anything related to Physics you can acces the [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) by using:  
``entity1->GetRigidbody()->``  
Then all the methods from the [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) will be accessible.  

## Content
### Constructors & Destructor
``Entity(Drawable)``: The basic constructor to draw an Entity.  
``Entity(Drawable, Rigidbody)``: The constructor used to create a drawable Entity with a physical body.  
### Methods  
``GetRigidbody()``: returns the [Rigidbody](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Rigidbody) of the Entity.  
``Update(RenderWindow)``: Updates the Entity's component.  
``draw(RenderTarget, RenderStates)``: overrides the drawing method from Sfml.  
