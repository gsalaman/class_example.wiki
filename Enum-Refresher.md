We often use integers to represent other abstract concepts.  Some examples:
* I've got a string of LED lights with various "display modes"....one for flashing leds, one for a solid color, one for rotating colors, etc.
* Representing a direction (north = 0, east = 1, etc)
* State in a state machine
* Various input types (1 for button press, 2 for button hold, 3 for timer expire...)

Instead of having to remember which number corresponds to which piece of meta-data, C allows for an "enum" concept, where we can use a readable name for each attribute.  Here's an example for "direction", used in our car-class example:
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
Here's what this does:  
* all of the capitalized "DIR_" entities are user-defined....I chose "DIR_NORTH" etc.  C will map the first one to the number 0, the second to 1, etc.  You can override this mapping by doing something like this in your list:
```
  DIR_CUSTOM = 42
```
...which would set my new "DIR_CUSTOM" direction to 42.  

By using a typedef, we're creating a new "type" for our enum that our program can use...C will treat this just like any of the built-in types (int, char, float, etc)...meaning we can now define a variable of "dir_type" like so:
```
dir_type my_dir;
```
...and then you can check or set the variable using the user name like so:
```
if (my_dir == DIR_NORTH)
{ 
  my_dir = DIR_SOUTH;
}
```
## Advanced concept:  table-driven string names for enums
Enums are great for user-readable coding, but when doing debug prints, you get the integer representing the enum rather than the human-readable label.  As an example, look at this snippet from turnRight() in our class example:
```
...
  Serial.print("Turned Right.  New dir = ");
  Serial.println(_currentDir);
}
```
The resultant print will show the integer for the direction.  For example, if the new direction was DIR_NORTH, we'd get:
```
Turned Right.  New dir = 0
```
In our printouts, we'd rather see north...we can do that by making a table of strings that represent each enum value.  For example:
```
char *dir_string_table[] =
{
  "North", // DIR_NORTH
  "East",  // DIR_EAST
  "South", // DIR_SOUTH
  "West"   // DIR_WEST
};
```
We have to be careful that each array index maps to the corresponding enum value.

Now, we can get a string (char *) that maps to a human readable value.  Here's a helper function that does the array derefernce for the user:
```
char *getDirString(dir_type dir)
{
  return(dir_string_table[dir]);
}
```
...and, using this in our class_example loop looks like this:
```
  audi->turnRight();
  Serial.print("The Audi is now going ");
  Serial.println(getDirString(audi->getDir()));
```
Let's break down that last Serial.println:
* The inner-most call is `audi->getDir()`.  The arrow representation (`->`) means that "audi" is a pointer, and calls getDir(), which returns a dir_type.
* Working outwards, the next call is `getDirString`, and it uses that dir_type returned from getDir to return a pointer to a character.
* Finally, `Serial.println()` takes that char * and sends it to our serial debugger.

This all yeilds a serial debug output like this:
```
Turned Right.  New dir = 0
The Audi is now going North
```
The first line is from the `turnRight()` method, and the second is created by our 2 serial prints.