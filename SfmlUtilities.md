# SfmlUtilities
This class is used to convert values between SFML & normal coordinates
## Content
``SfmlToWorld(const sf::Vector2i, sf::RenderWindow&)``: Converts an Sfml coordinate to a [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World) one.  
``WorldToSfml(const Vector2, sf::RenderWindow&)``: Converts a [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World) coordinate to an Sfml one.  

``pixelsMetersRatio``: The ratio of conversion between Sfml and the [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World).  
``epsilon``: The "minimal value" for comparison. 