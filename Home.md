# A simple class example
This example sketch shows how a c++ class works.

The main building block in Object-Oriented programming (OOP) is the object.  C++ lets us define objects as a `class`.  Each class has a `public` section and a `private` section.  The public section are the pieces of the class that everyone can use.  The private section are the pieces that only that class knows about.

In each of these sections, we can either put variables or methods.  Methods are the OOP way of saying "functions associated with this class".

## Car class
We're going to define a class that represents a car.  This car will have a couple attributes:  current speed, current direction, and the max speed it's allowed to go.  These will all be represented as private variables, like so:
```
  private:
    dir_type _currentDir;
    int      _currentSpeed;
    int      _maxSpeed
```
Note that we're using a custom type for direction...that is defined as an enum above our class definition like so:
```
/* dir_type:  used by the car class to show which direction we're going. */
typedef enum
{
  DIR_NORTH,
  DIR_EAST,
  DIR_SOUTH,
  DIR_WEST
} dir_type;
```
If you need a refresher on enums, click [here](https://github.com/gsalaman/class_example/wiki/Enum-Refresher).

Next, we're going to populate the `public` section of the class with the pieces of the class we're going to let the users touch.  Here's the whole class definition, with both public and private definitions:
```
class Car
{
  public:
    Car( void );
    Car( dir_type );
    void turnLeft( void );
    void turnRight( void );
    void speedUp( void );
    void slowDown( void );
    int getSpeed( void );
    dir_type getDir( void );

  private:
    dir_type _currentDir;
    int      _currentSpeed;
    int      _maxSpeed;
};
```
Note that by defining a class we're defining a `type` that can be instantiated later.  In this example, we've defined a `Car`, which can then be used just like someone would use an `int`...except it has different properties.

## Methods
In our class definition, we've told the user what the public methods are, but we haven't defined those methods yet.  You can define them inline, but we're going to do that separately below the class.  We're gonna start with a special method called the "constructor".  This is the method that gets called whenever someone instantiates a version of our class.  In the Car class, we have two constructors....we'll start with the one that has no parameters:
```
/*==========================================
 * Default Constructor
 * 
 * Sets default values for direction, speed, and max speed.
 ==========================================*/
Car::Car( void )
{
  _currentDir = DIR_NORTH;
  _currentSpeed = 0;
  _maxSpeed = 65;
}
```
All methods start with the name of the class, and then the function follows that and two colons...and the constructor *also* shares the name of the class.  Put another way, `Car::Car` tells the program that this is a constructor for the Car class.

This constructor is pretty simple...it takes no parmeters, and sets all the internal (private) variables to known values.  

We also have a second constructor...one that takes an initial starting direction:
```
/*=========================================
 * Car::Car (dir_type)
 * 
 * This constructor creates a car object pointed in the specified direciton.
 ==========================================*/
Car::Car( dir_type init_direction )
{
  _currentDir = init_direction;
  _currentSpeed = 0;
  _maxSpeed = 65;
}
```
Note that this constructor takes one parameter: our initial direction.

Having two functions with different parameter lists is called **overloading**.  The compiler will match the function call with the proper parameter types, and call that version of the function.

Next, we'll fill out the rest of the methods.  Here's one example...you can look at the source code for the rest.
```

/*==========================================
 * Public Method:  Car::speedUp
 * 
 * This method increases the car's internal speed by 5 until it reaches
 *  a cap.
 ============================================*/
void Car::speedUp( void )
{
  Serial.print("Speeding up --> ");

  _currentSpeed = _currentSpeed + 5;
  if (_currentSpeed >= _maxSpeed) 
  {
    _currentSpeed = _maxSpeed;
    Serial.print("Hit max speed:  ");
    Serial.println(_currentSpeed);
  }
  else
  {
    Serial.print("New Speed = ");
    Serial.println(_currentSpeed);
  }
  
}
```
One thing to note:  we didn't have to specify "return type" for the constructor...it returns an instance of the class.  For the rest of the methods, we *do* need to specify return type.  This one doesn't return anything, so we use void.

## Using our "Car" Class
We can instantiate variables of the "Car" class anywhere we would normally use variables...and their type is "Car" rather than "int" or "float" or "char" etc.  For example, we can define two local variables at the top of setup:
```
void setup() 
{
  Car tesla;
  Car toyota(DIR_EAST);
```
This gives us one car named `tesla` that uses the default constructor, and another named `toyota` that uses our overloaded constructor.

To call methods for these class instance variables, we use the "dot" notation, eg: `tesla.getDir()`.  Here's the full example, from setup:
```
void setup() 
{
  Car tesla;
  Car toyota(DIR_EAST);

  Serial.begin(9600);

  Serial.print("Tesla starting direction: ");
  Serial.println(tesla.getDir());
  Serial.print("Toyota starting direction: ");
  Serial.println(toyota.getDir());
  
  
  tesla.speedUp();
  toyota.turnRight();
```
...which yields the following serial output:
```
Tesla starting direction: 0
Toyota starting direction: 1
Speeding up --> New Speed = 5
Turned Right.  New dir = 2
```
One note:  our speedUp/slowDown and turn methods don't give us some indication of *which* car is speeding up or slowing down.  **Exercise for the reader:** how would you modify our class to give some indication of which car it was?

### Class pointers, New, and Delete
Another way we can use the class is with pointers.  Look at the following line above setup:
```
Car *audi;
```
This creates a pointer to a Car type...but doesn't actually make a car (yet).  Since this pointer is outside of our functions, it's a global variable.

Inside of setup, we create an instance of a car class with the `new` keyword, and set our pointer `audi` to point at it.  
```
  audi = new Car(DIR_SOUTH);
```
In this example, we're making a new instance of a Car, calling the overloaded constructor to set it's direction to DIR_SOUTH, and setting our global `audi` pointer to that Car instance.

To access it, we use the arrow notation (`->`).  Check out the following code in `loop()`:
```
void loop() 
{
  if (audi->getSpeed() < 25)
  {
    audi->speedUp();
  }
```
We're using the method `getSpeed` to check the audi's speed, and accellerating ONLY if we're below 25.

To continue our function, we'll then turn right, and print out the new direction.
```
  audi->turnRight();
  Serial.print("The Audi is now going ");
  Serial.println(getDirString(audi->getDir()));
  delay(2000);
```
Note we're using a table-driven approach to print out a human-readable direction...you can read more about that [here](https://github.com/gsalaman/class_example/wiki/Enum-Refresher#advanced-concept--table-driven-string-names-for-enums).
 
## Making your class an arduino library
To learn how to make your class into a library, click [here](https://github.com/gsalaman/class_example/wiki/Making-your-class-into-a-library)
