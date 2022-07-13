# World
This is the class used to create the 2d World in which the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine) can be used.  

## How to use

### Loop()
The World's main method is the ``Loop()``. It will call all the other methods and keep track of time between frames(deltaTime) with a [high_resolution_clock](https://en.cppreference.com/w/cpp/chrono/high_resolution_clock).  

### Init()
The ``Init()`` method is where all the non-dynamic elements of the world are instantiated.  

To use the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine) you will have to create it here with:  
``_engine = std::make_unique<PhysicsEngine>();``.  
You can then access all it's methods with:  
``_engine->``  
To use anything related to the World in the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine), you will have to create it in the World and give it to the engine. Ex:  
``BinarySpacePartitioning bsp = ...``  
``_engine->SetBSP(bsp);``  

In this current case the World is visualised in an [SFML Window](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Window.php) (sf::Window) that is a member of the World.  

### CheckEvents()
The ``CheckEvents()`` method is where all the **User Inputs** are checked.  
In the current case the [SFML Events](https://www.sfml-dev.org/tutorials/2.5/window-events.php) is used.  


### FixedUpdate()
The ``FixedUpdate()`` method is where all the **Physical Updates** are done.  
In this method the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine) Update is called with:  
``_engine->PhysicsUpdate(_deltaTime);``

### Update()
The ``Update()`` method is where all the **Graphical Updates** are done.  
In the current case it is related to [SFML's](https://www.sfml-dev.org/tutorials/2.5/graphics-draw.php) drawing methods.

## Content
``Loop()``: Loops through the different updates (CheckEvents, FixedUpdate, Update).  
``Init()``: Initialises the different elements needed to use the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine).  
``CheckEvents()``: User input Update.  
``FixedUpdate()``: Physical Update.  
``Update()``: Graphical Update.  
``AddCircleEntity(sf::Vector2i)``: Adds an [Entity](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Entity) to a given position in parameter (sf::Vector2i).  
``AddBoxEntity(sf::Vector2i)``: Adds an [Entity](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Entity) to a given position in parameter (sf::Vector2i).  
``Clear()``: Removes all entities.  

## Variables
``deltaTime``: The time elapsed between two frames. Used in the [PhysicsEngine](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/PhysicsEngine).