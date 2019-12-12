***
_The Class Functions_GUI is implements functions interface_
***

**Functions_GUI**

In addition to supplying basic Collection functions this class can draw functions in a JFrame GUI ,read functions from file and creating a collections from them, save the collection into a text file.

**Methods:**

**initFromFile(String file)** - This function implements reading from file string given as following : each line begin reading from "f(X)="  and adds each line to the collection in way that the function is valid.

**saveToFile(String file)** - This function write or overwrite to the given string file as each function goes into a new line with "f(x)=" at the beginning.

**drawFunctions(int width, int height, Range rx, Range ry, int resolution)**- This function will create a new JFrame with the given parameters and draws the functions that are in the collection in random colors.

**drawFunctions(String json_file)** - This function draws as the previous function but with parameters from given Json file. if the function cannot read parameters from Json file it will draw it with the following :
* Width:1000
* Height:600
* Resolution:200
* Range_X:[-10,10]
* Range_Y:[-5,15]