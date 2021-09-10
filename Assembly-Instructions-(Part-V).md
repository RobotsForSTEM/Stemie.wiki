## Part V - Preparing the Sensors
<P>

Sensors are electronic components that allow a robot or electronic system to understant the surrounding environment in parameters such as position, orientation, speed, acceleration, distance, temperature, luminance, etc.  
Your robot is equipped with two different sensors:  
  * HC-SR04 Ultrasonic Sensor
  * 3-channel infrared tracking module  
<P>

### The HC-SR04 Ultrasonic sensor  

<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/HC-SR04.png" width="275"></div>
<P>

The HC-SR04 is a 4 pin module (Vcc, Trigger, Echo and Ground) and is a simple sensor that can be used in many a applications where you are required to measure distance or sensing objects.  
The HC-SR04 provides 2cm - 400cm non-contact measurement function with a ranging accuracy that can reach 3mm. The module includes ultrasonic transmitters, receiver and control circuit. 

**How does it work?**
<P>

The Ultrasonic transmitter sends an ultrasonic wave that travels at the velocity of sound (340M/S) and when it gets interrupted by any material it gets reflected back toward the sensor. The reflected wave is "captured" by the Ultrasonic receiver module and a distance is calculated by using a simple _Distance = (Speed × Time)/2_ formula.  
<P>

To connect the HC-SR04 to your robot you will need:
   * 1x HC-SR04 Ultrasonic Sensor
   * 2x 10 cm M-F jumper cable
   * 2x 20 cm F-F jumper cable


<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/142.jpg" width="750"></div>
<P>

Grab the two 10 cm M-F jumper cables and place them in the Vcc and GND pins of the HC-SR04 Ultrasonic Sensor.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/145.jpg" width="750"></div>
<P>

You should now pick the two 20 cm F-F jumper cable and place them in the ECHO and TRIG pins of the HC-SR04.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/146.jpg" width="750"></div>
<P>

The ultrasonic sensor will be placed in the bottom platform so you need to have it with you to continue...  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/148.jpg" width="750"></div>
<P>

You will need to remove the red tape from the platform... just the red tape, don't forget...
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/149.jpg" width="750"></div>
<P>

And now, place the sensor in the silicon tape to attach it to the platform.  
**Make sure that the sensor is in the exact position** as in the following picture. this will allow an easier access to the jumper cables for better handling.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/151.jpg" width="750"></div>
<P>

Let's connect the current cables...  
Grab the two jumper cables that are in the Vcc and GND pins...  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/152.jpg" width="750"></div>
<P>

... and pass them through the hole in the platform.

<P>
<TABLE>
<TR>
<TD><div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/153.jpg" width="350"></div></TD>
<TD><div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/154.jpg" width="350"></div></TD>
</TR>
</TABLE>
<P>

Now, connect the **GND jumper cable to the -** side of the breadboard and the **Vcc jumper cable to the +** side of the breadboard.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/156.jpg" width="750"></div>
<P>

To successfully complete this step of the assembly, make sure your sensor if attached to the platform and the jumper cables lie as depicted in this CHECKPOINT.  
<P>
<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/157.jpg" width="750"></div>
<P>

### The 3-channel infrared tracking module  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/3-channel_infrared.png" width="275"></div>
<P>

Your robot is also equipped with a 3-channel infrared tracking module that allows it to optically follow a line on the floor. Line following is one of the ways to implement navigation in a robotic vehicle.
It's a 5 pin module (Vcc, Gnd, L, C, R) with 3 sets of IR (infrared) Transmitter / Receiver pairs and Detection LED indicators.
<P>

**How does it work?**
<P>
Line tracking sensors work by using the reflection rates of the different colors or materials. Placing a robot over a black line, for example, will allow the sensor to detect a difference in the amount of reflection between the line you are trying to follow and the remaining surface of the floor. The line can either be more or less reflective than the surrounding surface. Its important is that there is a significant difference in the reflection rate so that the sensor can detect it so you can either have a white surface with a black line or a black surface with a white line.  

The sensor emits an infrared beam downward and measures the reflection to determine if it is positioned over the line or not.  

This behaviour applied to the 3 sensors will allow to track a line and make your robot follow a path.  
<P>

To connect the 3-channel infrared tracking module to your robot you will need:
   * 1x 3-channel infrared tracking module
   * 2x 10 cm M-F jumper cable
   * 3x 20 cm F-F jumper cable
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/158.jpg" width="750"></div>
<P>

Grab the two 10 cm M-F jumper cables and place them in the Vcc and GND pins of the 3-channel infrared tracking module.  
<P>
<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/159.jpg" width="750"></div>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/160.jpg" width="750"></div>
<P>

Now, grab the three 20 cm F-F jumper cables and place the in the remaining pins of the module.  
<P>
<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/161.jpg" width="750"></div>
<P>

If all steps were performed correctly, your robot should look like the one in the following picture.  
Try to check everything and if you notice any problems, go back and correct them before continuing.  
<P>

And.. don't worry... The 3-channel infrared tracking module will only be attached to the platform in a later step.
<P>
<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/162.jpg" width="750"></div>
<P>

## Congratulations!! You've just completed another phase of this project.


| [Go back to part IV](https://github.com/RobotsForSTEM/Stemie/wiki/Assembly-Instructions-(Part-IV))   |  [Go to part VI](https://github.com/RobotsForSTEM/Stemie/wiki/Assembly-Instructions-(Part-VI))  |