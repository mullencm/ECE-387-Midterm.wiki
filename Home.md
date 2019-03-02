This is my GitHub page for my ECE 387 Midterm Project. The chips I worked with for this Midterm Project were the water level sensor and the water flow sensor.

**What they are and how they work:**

**Water flow sensor:**
A water flow sensor consists of three parts. These parts being a plastic body, a water rotor, and a hall-effect sensor. The body encases the motor so the only water entering the sensor is coming from the input of the valve and exiting through the output. The water rotor, with a magnet attached to it, turns as water flows through it and the hall-effect sensor, which measures every time that magnet passes it, then outputs a pulse signal dependant on the flow speed. While the name contains the word water, the rotor will still turn as long as it is given a force such as a heavy breath of air. The water flow sensor I bought from OddWires.com cost $5.95, but they can be built or purchased for slightly less. An example of how a hall sensor works is shown below.

![](https://i.stack.imgur.com/ymuSe.png)

**Working Flow Sensor is shown here:**

[https://youtu.be/OunP_IeEU54](https://www.youtube.com/watch?v=OunP_IeEU54)

**Water Level Sensor:**
The water level sensor operates with the metal strips attached to it. These exposed traces are connected to a ground plane and next to them are additional traces containing an extremely small resistance. Once the water comes into contact with the exposed trace, it will then short the additional traces with the small resistivity to the grounded traces. Until this, the additional traces measure "high" until triggered by the water. Within Arduino, the measured "high" outputs a pin value of 0. The sensor was also bought from OddWires.com for 99¢ which was about the average price for a single purchased sensor.

**Working Flow Sensor is shown here:**

[https://youtu.be/JhlSHeyj0zc](https://www.youtube.com/watch?v=JhlSHeyj0zc)