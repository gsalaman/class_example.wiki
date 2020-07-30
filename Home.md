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
