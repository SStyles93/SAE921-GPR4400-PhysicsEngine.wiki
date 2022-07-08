# SfmlUtilities
This class is used to convert values between [SFML](https://www.sfml-dev.org/index-fr.php) and [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World) coordinates

## Content

``pixelsToMeters(sf::Vector2f)``: Converts an [SFML](https://www.sfml-dev.org/index-fr.php) Vector of floats to a [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World) [Vector2](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Vector2).  
``pixelsToMeters(sf::Vector2u)``: Converts an [SFML](https://www.sfml-dev.org/index-fr.php) Vector of unsigned ints to a [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World) [Vector2](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Vector2).  
``pixelsToMeters(sf::Vector2i)``: Converts an [SFML](https://www.sfml-dev.org/index-fr.php) Vector of ints to a [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World) [Vector2](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/Vector2).  
``pixelsToMeters(float)``: Converts an [SFML](https://www.sfml-dev.org/index-fr.php) pixel value to a [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World)'s meter value.  

``SfmlToWorld(const sf::Vector2i, sf::RenderWindow&)``: Converts an [SFML](https://www.sfml-dev.org/index-fr.php) coordinate to a [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World) one.  
``WorldToSfml(const Vector2, sf::RenderWindow&)``: Converts a [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World) coordinate to an [SFML](https://www.sfml-dev.org/index-fr.php) one.  

``pixelsMetersRatio``: The ratio of conversion between [SFML](https://www.sfml-dev.org/index-fr.php) and the [World](https://github.com/SStyles93/SAE921-GPR4400-PhysicsEngine/wiki/World).  
``epsilon``: The "minimal value" for comparison. 