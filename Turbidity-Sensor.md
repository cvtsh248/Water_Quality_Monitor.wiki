# Background information

[Turbidity](https://en.wikipedia.org/wiki/Turbidity) refers to the cloudiness of water. A high turbidity can indicate the presence of bacteria, or undissolved chemical contaminants. To measure the cloudiness of water, one needs to identify how much light passes through the water. The more light that passes through, the less cloudy the water. One can use a light dependent resistor (LDR) as the "eye" that will "see" the light, and a red LED as a light source. The light source will be placed perpendicular to the LDR on a flat surface. The water should flow between the light source and the LDR. 

In terms of operation, the sensor should be dipped in water, and for that reason, it must be waterproofed. 

Note that the sensor must be connected to the [main board](https://github.com/cvtsh248/Water_Quality_Monitor/wiki/Main-Board) in order to work. The main board is the board that interfaces the sensors with the Arduino and contains much of the hardware required for the sensors to function. The sensors are incomplete without it. Building instructions for it can be found [here](https://github.com/cvtsh248/Water_Quality_Monitor/wiki/Main-Board).

An image of the sensor can be seen below:


<img src="https://user-images.githubusercontent.com/22143520/61607328-ce649380-ac80-11e9-9a71-d758db0b05ea.jpg" width="196" height="174">

_fig 1_

# Build Instructions

The materials required for this sensor are as follows:
* Bottle cap
* LDR
* Red LED
* Wire
* Solder
* Soldering iron
* Ruler
* Crimp terminal that fits into a female header (or male jumper wires)
* Wire cutter
* Heat shrink tubing (for covering solder)
* Hot glue (for waterproofing and structure)

The building instructions for this sensor are as follows:
1. Cut a red wire to a length of 20 cm, a black wire to a length of 20 cm and 2 other wires each to a length of 20 cm.
1. Solder a red wire (at least 20 cm) to the anode of the LED, and a black wire (at least 20 cm) to the cathode of the LED.
2. Put heat shrink tubing over the soldered joints between the LED and wires.
3. Solder wires to the legs of the LDR. Make sure the wires are at least 20 cm in length.
4. Repeat step 2, but for the LDR.
5. If you have a crimping tool, crimp the other ends of the wires with crimp terminals (the type that fit into female header pins). If you do not have a crimping tool, cut some male jumper wires, and strip the end that has not been crimped. Then, solder the male jumper wires to the other ends of the wires.
6. Place the LED and LDR, facing each other on the surface of the bottle cap about 8 mm to 10 mm apart, as seen in _fig 1_.
7. Hot glue the components to the surface of the bottle cap as seen in _fig 1_. Cover all exposed metal contacts with hot glue. The glass part of the LED and the front face of the LDR do not need to be covered in hot glue, as they are not conductive.
