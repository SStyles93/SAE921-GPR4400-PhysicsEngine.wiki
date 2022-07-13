# Vector2
This is a struct used for everything related to 2 dimensional Vectors.  

## Content
### Constructor & Destructor
Constructor : ``Vector2(const float, const float)``: Takes two floats as coordinates.  
Destructor: Default. 
 
### Public Methods
``Magnitude()``: Returns the lenght of the Vector2.  
``SqrMagnitude()``: Returns the square lenght of the Vector2.  
``Dot(const Vector2&)``: Returns the Dot product of this Vector2 and the given one in parameter.  
``Normalized()``: Returns the lenght of the Vector2 so that its components equal 1.  
``RightOrtho()``: Returns the right orthogonal of the Vector2.  
``LeftOrtho()``: Returns the left orthogonal of the Vector2.  
``ToString()``: Outputs the X and Y values.  
``SetOrigin(const Vector2&)``: Sets the origin of the Vector2 to the given ones (X and Y).   


### Operator overloading
``operator+(const Vector2&)``: Gives the possibility to add two Vector2 together.  
``operator-(const Vector2&)``: Gives the possibility to substract two Vectors.  
``operator+=(const Vector2&)``: Gives the possibility to add a Vector2's value to the base value of a Vector2.  
``operator-=(const Vector2&)``: Gives the possibility to substract a Vector2's value to the base value of a Vector2.  
``operator/(const float&)``: Gives the possibility to divide the vector by a scalar (float).  
``operator*(const float&)``: Gives the possibility to multiply the vector by a scalar (float).  
``std::ostream& operator<<(std::ostream&, const Vector2&)``: Enables to output (std::cout) the values of the X and Y axis.  

### Variables
``float _x``: The X value of the Vector2.  
``float _y``: The Y value of the Vector2.  