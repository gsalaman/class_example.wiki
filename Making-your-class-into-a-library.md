This page assumes you've already worked through the class basics found [here](https://github.com/gsalaman/class_example/wiki)
# Intro
To make this class into a library, we need to split it up into a couple files:
* the **source** file (.cpp) contains the implementation of our class.
* the **header** file (.h) contains the external interface for that class.

# Header File
In our example, we have a couple things that want to go into the header file:
* we need the class definition of the Car itself
* this class definition uses dir_type, so we need to have defined that before we define the class.
* If we want our "string translation" function, we'll need its prototype in the header file as well.

Any arduino sketch that uses our class will need to `#include` this header file.  This leads to a tricky bit:  whenever a program does a “#include”, the pre-processor *COPIES* the code from that header file into the current source file.  This can be an issue, as if multiple modules include the same source file, you end up with duplicate definitions, and the compiler doesn’t like that.  There is some boiler-plate code most folks use to get around this:
```
#ifndef _MYFILE_H
#define _MYFILE_H
/* your code goes here */

#endif  /* _MYFILE_H */
```

# Source File
The source file will contain all of our method implementations.  We'll also include our helper function that returns the string mapping for dir_type.

# Location, location, location...
For arduino libraries, the source file, header file, and library location all need to share a common name.  For our example, we'll just use "car".

We'll need to make a folder under the arduino "libraries" folder with that common name...on my mac, it's under Documents/Arduino/Libraries.  I'll put the car.cpp and car.h files in there.

If you want to look at the library implementation, it can be found in this repo:  
https://github.com/gsalaman/car

# Other implementation notes
## Extern
In our header file, we're creating a function prototype for our "getDirString" helper function.  It looks like this:
```
/*============================================
 * Function:  getDirString
 *
 * This function takes a dir_type and returns
 * a human-readable string.
 *==========================================*/
extern char *getDirString(dir_type dir);
```
Note that we're using the `extern` keyword...it's a note to the compiler that the implementation for the function lives elsewhere (in this case our .cpp file)
## Static
In our source file, we've made the `dir_string_table` "static".  This means that entities outside of this source file can't access this name directly...they have to use our access function `getDirString`.

## Serial fun and includes
Our class requires serial to be initialized before using it...but to let our source file know about `Serial` calls, we need to add the following line to our source file:
```
#include <Arduino.h>
```
Note that we're also including `car.h` to share our class definition.

# Usage...the car_client
Now our arduino sketch can be much simpler...it just needs to include car.h to instantiate and manipulate car variables.  You can find a sample version of the sketch [here](https://github.com/gsalaman/car_client)


