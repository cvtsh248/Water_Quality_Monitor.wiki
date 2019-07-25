Calibration for the sensors is recommended, but not entirely necessary given that the project works on a relative scale dependent on the standard deviation of the sensor readings. 

Note that the calibration is only accurate within a certain range. Even if the calibration is inaccurate, the system will still work correctly.

The calibration process for the sensors is shown below.

## TDS sensor
For calibrating the TDS sensor, you just need something that changes the conductivity of water and some distilled water. 

First, make five water based solutions with different concentrations of the compound. After this, run the front end script on your computer, and run the back end script on the Arduino. Drop the TDS sensor into the first solution. On the front end script, press the button that says "Data" three times (put a gap of around a second between the clicks). The front end script should display, "Value of TDS: " followed by the TDS sensor value. Record this value, dry the TDS sensor, and repeat the last three steps, until you have taken a reading for all five concentrations. Now, you need to find the relationship between the TDS sensor value and your readings. 

First, you must graph your data. In this case, you would want to put the sensor value on the X axis and the concentration of your compound on the Y axis, because you want to derive the concentration from the sensor value. 

Depending on the compound you use, the relationship you get may be linear, exponential or quadratic. This can be identified through the shape of the graph. For those of you who are unaware of how to do this, click [here](https://virtualnerd.com/algebra-1/quadratic-equations-functions/linear-exponential-comparison/linear-exponential-comparison-graphing-examples/determine-function-type-from-graph) to find out how.

Now you need to find the approximate equation for your data. This should be pretty easy because most graphing software like Google Sheets (which is free) and Excel allow you to draw a trendline and display its equation. There should be a setting allowing you to choose what type of trendline to draw (i.e. linear, exponential, etc.).

Once you have found the equation, you need to edit Front_End.pde. 

The program will then return the gradient, constant and formula for the line created by the relationship between the sensor and the concentration. Now, go to the front end script, (Front_End.pde) and comment out/remove lines 119, 179 and 181. Then un-comment lines 120, 180 and 182. Follow the instructions given after the semicolons at lines 120, 180 and 182. 

And that's all there is to calibrating the TDS sensor.

## Turbidity sensor 
The turbidity sensor can be calibrated in the same way as the TDS sensor, except the 5 solutions will have to be of different turbidity values (usually in NTU). Also, instead of commenting out/removing lines 119, 179 and 181, comment out and remove lines 140, 190 and 192. Instead of un-commenting lines 120, 180 and 182, un-comment lines 141, 191 and 193. Follow the instructions given after the semicolons at lines 141, 191 and 193. 