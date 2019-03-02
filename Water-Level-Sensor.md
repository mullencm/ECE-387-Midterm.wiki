**Description:** This experiment showcases the functionality of the water level sensor. The water level sensor is hooked up to the Arduino UNO board's Analog port in order to read data coming from it. The water sensor was at first dipped into water to test how it differentiates how far it is submerged. Colored LEDs will light up according to how far the sensor is submerged. As an addition to this experiment, the pin values of other fluids were monitored.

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

![](https://i.imgur.com/iq9fVEd.jpg)

The final product should look exactly like this one.

**Results:**

The red LED is lit once the program begins, as the sensor is not yet submerged. After a small amount of the sensor is dipped into the water, the red LED turns off and the yellow LED turns on. Once most of the sensor is submerged, the yellow LED turns off and the green LED turns on.

![](https://i.imgur.com/l9wrHCg.png)

**Discussions:**

Depth can be successfully measured and recorded by the sensor, and the lights are successful in altering based on how much of the sensor is submerged. However, the sensor does not give precise measurements, or units to the measurements. The sensor outputs a pin value, a voltage value, and not in direct units. While I attempted to stick the sensor into the water and measure physical depth to relate to the pin values, this could be inaccurate and disproven by dropping a single drop of water on the sensor towards the top and "cheating" a larger depth. So it was very difficult to measure an accurate reading considering the sensor does not measure the distance from its top to its bottom. 

**Conclusion:**

For a simple system that does not need an extremely precise depth reading or a large depth measurement as the sensor can only record 42.3mm deep (approximately 1.65 inches) this specific Funduino Water Level Sensor would do a good job. 

**Further Discussion:**

While the regular water used in this lab had a pin range of around 170-370 I decided to test some other fluids to see if that would differ. I tested and found that saltwater had a pin range of 200 - 380, orange juice had a pin range of around 280 - 460, milk had a pin range of 280-390, and coke had a pin range of 260-430 as well as the foam created from pouring the coke did not seem to create a measurable range from the sensor. I did this short test as I was interested in how I could apply this to my final project, making a drink dispenser. While these values differ from fluid to fluid, I feel code could be written to differentiate which drink was selected and choose an adequate pin value to stop dispensing the drink. The problem resulting from that is how to insert the device into the cup and how to sanitize it. I attempted to spray it vigorously with dish cleaner to see if it would function afterward, and it did. But this would be a topic in another project.