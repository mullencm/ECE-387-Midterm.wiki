**Description:** This experiment showcases the functionality of the water level sensor. The water level sensor is hooked up to the Arduino UNO board's Analog port in order to read data coming from it. The water sensor was at first dipped into water to test how it differentiates how far it is submerged. 

**Materials:** 

•Arduino Uno and correspondent Software

•Breadboard

•Three 1000 Ohm Resistors

•Cup of water

•Funduino Water Sensor

•Green, Yellow and Red LEDs

•Three male to female wires

•One male to male wire

**Process:**

1) Create a common ground for the LEDs by running the male to male wire from a ground pin in the Arduino UNO board and into a common ground. 

2) Place one end of the three resistors in the Arduino UNO's digital pins 11,12, and 13. Place the other end of each resistor into their own rows in the breadboard.

3) Connect the LEDs from the end of each resistor into the common ground. To mimic a stoplight place the green LED in series with the resistor of pin 13, place the yellow LED in series with the resistor of pin 12, and place the red LED in series with the resistor of pin 11.

4) Connect the Funduino Water Sensor to the Arduino UNO board. Using the male to female wires, connect the Signal port on the sensor, labeled with an S, to pin A0 on the Arduino board. Connect the negative terminal on the sensor, labeled with a -, to a ground pin on the Arduino. Connect the positive terminal on the sensor, labeled with a +, to a 5 Volt voltage source on the Arduino.

5) Verify and upload code to the Arduino board. Once this is done, slowly dip the sensor into a cup of water, using caution, and observing both the Arduino serial monitor and the changing of the LEDs.

![](IMG_5527.JPG)

The final product should look exactly like this one.

**Results:**

The red LED is lit once the program begins, as the sensor is not yet submerged. After a small amount of the sensor is dipped into the water, the red LED turns off and the yellow LED turns on. Once most of the sensor is submerged, the yellow LED turns off and the green LED turns on.

**Discussions:**

