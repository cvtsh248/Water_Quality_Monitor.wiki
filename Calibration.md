Calibration for the sensors is recommended, but not entirely necessary given that the project works on a relative scale dependent on the standard deviation of the sensor readings. 

The calibration process for the sensors is shown below

## TDS sensor
For calibrating the TDS sensor, you just need something that changes the conductivity of water and some distilled water. 

First, make five water based solutions with different concentrations of the compound. After this, run the front end script on your computer, and run the back end script on the Arduino. Drop the TDS sensor into the first solution. On the front end script, press the button that says "Data" three times (put a gap of around a second between the clicks). The front end script should display, "Value of TDS: " followed by the TDS sensor value. Record this value, dry the TDS sensor, and repeat the last three steps, until you have taken a reading for all five concentrations. Now, you need to find the relationship between the TDS sensor value and your readings. 

I have written a c++ [script](https://github.com/cvtsh248/Water_Quality_Monitor/tree/master/Calibration) (this can be found in the folder called "Calibration") that returns a formula given 5 coordinates. The folder contains a compiled version and the raw script. You can either run the compiled version or just compile the script yourself. Once you have run the script, you will be prompted to type in an X value. For this X value, type in the sensor reading that you received. Then you will be prompted to type in a Y value. For this, type in the corresponding concentration of the compound in ppm. The program will keep prompting you for X and Y values until you have entered a total of 5 coordinates.

The program will then return the gradient, constant and formula for the line created by the relationship between the sensor and the concentration. Now, go to the front end script, (Front_End.pde) and comment out/remove lines 119, 179 and 181. Then un-comment lines 120, 180 and 182. Follow the instructions given after the semicolons at lines 120, 180 and 182. 

And that's all there is to calibrating the TDS sensor.

## Turbidity sensor 
The turbidity sensor can be calibrated in the same way as the TDS sensor, except the 5 solutions will have to be of different turbidity values (usually in NTU). Also, instead of commenting out/removing lines 119, 179 and 181, comment out and remove lines 140, 190 and 192. Instead of un-commenting lines 120, 180 and 182, un-comment lines 141, 191 and 193. Follow the instructions given after the semicolons at lines 141, 191 and 193. 