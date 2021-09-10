## Part IV - Connecting the Motor controler e the RGB LED

The Arduino Nano v3 is a small microcontroller board based on the ATmega328.  
As this microcontroller will act like the central nervous system, coordinating its actions and the information from the sensors, and receiving and transmitting signals to and from all the components of the robot.  
This information is usefull because it prepares for the steps to come...  
In order to be able to communicate with the other parts of the robot, the Arduino must be connected to every other component.  This is done, in our case, using the jumper cables.  

### Connecting the Motor controler

The motor controller uses six signal cables to connect to the arduino, three cables to each motor.  
To connect it you will need:  
   * 6x 10 cm F-F  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/096.jpg" width="750"></div>
<P>

The connection between the Motor Controller and the Arduino should be done according to the following table:  

| Motor Controler Pin | Arduino Pin | Controls the... |
| --------------------| ----------- | --------------- |
| ENA  | D6 | Left Motor speed |
| IN1  | A0 | Left Motor direction |
| IN2  | A1 | Left Motor direction |
| ENB  | D5 | Right Motor speed |
| IN3  | A2 | Right Motor direction |
| IN4  | A3 | Right Motor direction |
<P>

Start by connecting the six jumper cables to the L298N Motor controller.

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/099.jpg" width="750"></div>
<P>

Now, slightly detach the left and right cables, connected to the ENA and ENB pins on the motor controller.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/100.jpg" width="750"></div>
<P>

Connect the **ENB** pin on the motor controller to the **D5** pin in the arduino.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/102.jpg" width="750"></div>
<P>

Then, connect the **ENA** pin on the motor controller to the **D6** pin on the arduino.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/103.jpg" width="750"></div>
<P>

Now, grab the remaining four jumper cables and connect each of them to the corresponding pin in the arduino.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/104.jpg" width="750"></div>
<P>

To make it easier, start with the **IN1 / A0** pins and all cables fit, in the same order, in the arduino.  
Do not forget to refer to the table of cable connections.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/105.jpg" width="750"></div>
<P>

### YOU'VE REACHED A CHECKPOINT.  
<P>

If you havent done it, refer to the table of cable connections to check the six jumper cables you just connected.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/106.jpg" width="750"></div>
<P>


### Auxiliary power cables

To prepare the power supply to the breadboard (placed under the robot), we will need to use  **2x 20 cm M-F jumper cables**.

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/107.jpg" width="750"></div>
<P>

We will use the regulated **5v pin** and a **GND pin** in the arduino so you should connect one of the cables to each of the pins.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/108.jpg" width="750"></div>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/109.jpg" width="750"></div>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/110.jpg" width="750"></div>
<P>

You should pass the jumper cables through the rectangular cable-pass hole in the top platform to save them for future use.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/111.jpg" width="750"></div>

### Connecting the RGB LED
<P>

Your robot is equipped with an RGB LED module wich is basically a combination of 3 LEDs (Red, Green and Blue) in one package.  
You can light the LED with almost any color by mixing the three base colors, lighting each led with different intensities,  as our eyes will only see the resulting combination of colors.  

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/rgb.png" width="200"></div>
<P>

To connect it you will need:  
   * 3x 10 cm F-F  
   * 1x 10 cm M-F  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/112.jpg" width="750"></div>
<P>

To start this connections, just grab the M-F jumper cable, and attach it to the GND pin on the LED module.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/114.jpg" width="750"></div>
<P>

And attach the other three F-F jumper cables to the R, G and B pins.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/115.jpg" width="750"></div>
<P>

The result should look like this.  
Note the position of the M-F jumper cable.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/116.jpg" width="750"></div>
<P>

Now, place the LED in the top platform...
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/118.jpg" width="750"></div>
<P>

... and apply a little hot glue, if necessary.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/120.jpg" width="750"></div>
<P>

To connect the RGB LED to the arduino, you need to grab the three jumper cables that are connected to the R, G and B pin on the LED.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/133.jpg" width="750"></div>
<P>

Pass them through the rectangular hole in the platform...
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/134.jpg" width="750"></div>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/136.jpg" width="750"></div>
<P>

... and connect them to the Arduino, according to the following table:  
<P>

| RGB LED Pin | Arduino Pin |
| ----------- | ----------- |
| R | D11 |
| G | D10 |
| B | D9  |

<P>

<TABLE border="0">
<TR>
<TD><div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/137.jpg" width="222"></div>
</TD>
<TD><div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/138.jpg" width="222"></div>
</TD>
<TD><div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/139.jpg" width="222"></div>
</TD>
</TR>
</TABLE>
<P>

If you want to visually verify the connections, you can always do it by checking the color of your cables on both ends and see if their **positions** match the following picture.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/140.jpg" width="750"></div>
<P>

## Congratulations!! You've just completed another phase of this project.



|  [  Go back to part III  ](https://github.com/RobotsForSTEM/Stemie/wiki/Assembly-Instructions-(Part-III))   |  [  Go to part V  ](https://github.com/RobotsForSTEM/Stemie/wiki/Assembly-Instructions-(Part-V))  |


