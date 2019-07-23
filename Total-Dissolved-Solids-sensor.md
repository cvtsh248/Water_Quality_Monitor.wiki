# Background
[Total Dissolved Solids (TDS)](https://en.wikipedia.org/wiki/Total_dissolved_solids) is a measurement of the organic and inorganic content dissolved in water. A high TDS can indicate the presence of chemical contaminants, or simply a high mineral content. 

The TDS of water can be identified by measuring its conductivity. So, you can just treat water like a resistor. To measure resistance, one can build a voltage divider.

Note that the sensor must be connected to the [main board](https://github.com/cvtsh248/Water_Quality_Monitor/wiki/Main-Board) in order to work. The main board is the board that interfaces the sensors with the Arduino and contains much of the hardware required for the sensors to function. The sensors are incomplete without it. Building instructions for it can be found [here](https://github.com/cvtsh248/Water_Quality_Monitor/wiki/Main-Board).

# Building instructions
The materials required are as follows:
* Plug with 2 functional prongs
* Wire cutter/stripper
* Craft knife
* Crimp terminal, the type that fits into a female header (if not available, soldering iron and two male jumper wires).
* Heat shrink tubing

The instructions are as follows:
1. Cut the wire of the plug, such that you have at least 10 cm of wire sticking out of the plug.
2. Remove some of the jacket around the two wires inside it.
3. Strip the two wires inside.
4. Crimp the wire, or alternatively, cut the male jumper wires, strip the ends that have not been crimped and solder them to the stripped ends of the two wires attached to the plug.
5. Put heat shrink tubing on the joints
