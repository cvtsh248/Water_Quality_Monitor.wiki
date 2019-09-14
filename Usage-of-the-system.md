# Taking Readings and evaluating the front end's output
At least one reading should be taken every day. This system works on standard deviation, so the more readings you take, the more accurate the system will be at reporting significant changes in your water. For more information, click [here](https://github.com/cvtsh248/Water_Quality_Monitor/wiki/Operational-Principle).

Ideally, use a dark cup for taking readings, because the turbidity sensor works on optics. The background light cancelling algorithm is not ideal. 

You will first need to fill up a glass with the water you want to take the reading from and drop the Total Dissolved Solids (TDS) sensor and Turbidity sensor in the glass.

To take a reading, press the button labelled, "Data" three times to get the most recent data. Every time you press the button, you will notice that the LED on the turbidity sensor will turn on. Wait for the LED to turn off before you press "Data" again. Then, press the save button, to save the data to your disk. For the first 10 to 15 readings, there will be false triggers. So, if you see "Abnormal: true" just ignore it (for the first 10 to 15 readings).  

If there is a significant change in a sensor reading, you will see the text "Abnormal: true". In terms of taste or look, the water may not seem very different to us, but these sensors are definitely more sensitive than human tongues or eyes. 

# Front End GUI
## Buttons
### "Data" button
When the button labelled "Data" is clicked, the front end receives one TDS and one turbidity reading. The Arduino takes a reading only when this button is clicked.

### "Save" button
This button saves the data received to two files, one for turbidity and one for TDS. Saving the data after taking a reading is necessary so that when the script is re-opened, it can load up readings from a previous session. If you took one reading a day ago, and you pressed save, you could run the script again and the standard deviation calculation would account for the reading you took a day ago.

### "Reset" button
This button clears all the saved data. This should be pressed after an anomaly is detected because the anomaly will impact the standard deviation of the data, which in turn impacts the system's judgment. But do not press this button until you have taken at least 10 readings, because the system will falsely trigger for the first few readings.

## Miscellaneous
There is a bit of text that says "Abnormal: ", followed by "true" or "false". Should the system find a significant change in TDS or Turbidity, you would see "Abnormal: true". Otherwise, you would see, "Abnormal: false". But do not take the reading seriously until you have taken at least 10 readings, because the system will falsely trigger below 10 readings. 