In order to set up the software, you need to install the Arduino IDE (for the Arduino, back end) and the Processing IDE (the front end). 

In terms of libraries, you will need to install the controlp5 library for the processing script to run. In order to install this library, click on sketch > Add Library, which will then open up a window. In the window, go to the search bar and type in, controlp5, and select the controlp5 library to install.

Before going any further, you should bind your Arduino to one particular serial port so that you don't need to keep changing the code. [This Stack Overflow answer](https://unix.stackexchange.com/a/183492) answer explains how to do it quite nicely.

A bit of the processing code will have to be changed before running it. In the file, Front_End.pde (a processing script), at line 93, `arduino = new Serial (this, "/dev/ttyACM0", 9600);`, replace `/dev/ttyACM0` with the path to your Arduino's device file.

Now all that needs to be done is to download and run the code on the Arduino, which can be done at the click of a button. Then, quit the Arduino IDE and run the Processing script. If you get an error along the lines of the port being busy, then spam the reset button on the Arduino and re-run the Processing script until the program works.