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
The source file will contain all of our method implementations.