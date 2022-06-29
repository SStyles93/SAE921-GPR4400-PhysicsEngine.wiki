# SfmlUtilities
This class is used to convert values between SFML & normal coordinates
## Content
``SfmlToWorld(const sf::Vector2i, sf::RenderWindow&)``: Converts an Sfml coordinate to a World one.  
``WorldToSfml(const Vector2, sf::RenderWindow&)``: Converts a World coordinate to an Sfml one.  

``pixelsMetersRatio``: The ratio of conversion between Sfml and the World.  
``epsilon``: The "minimal value" for comparison. 