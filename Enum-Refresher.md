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
