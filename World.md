# World
This is the class used to create the 2d World in which the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine) is used.  

## Content
``Loop()``: Loops through the different updates (CheckEvents, FixedUpdate, Update).  
``Init()``: Initialises the different elements needed to use the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine).  
``CheckEvents()``: Update for the user's input.  
``FixedUpdate()``: Physical Update.  
``Update()``: Graphical Update.  
``AddEntity(sf::Vector2i)``: Adds an [Entity](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Entity) to a given position in parameter (sf::Vector2i).  
## Variables
``deltaTime``: The time elapsed between two frames. Used to do steps in the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine).