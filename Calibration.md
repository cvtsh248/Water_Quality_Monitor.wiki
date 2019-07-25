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

Look at lines 119 to 122 and 183 to 190 (in Front_End.pde) for more information about what to edit.

And that's all there is to calibrating the TDS sensor.

## Turbidity sensor 
The turbidity sensor can be calibrated in the same way as the TDS sensor, except the 5 solutions will have to be of different turbidity values (usually in NTU). Also, look at lines 142 to 145 and 198 to 206 for more information about what to edit.