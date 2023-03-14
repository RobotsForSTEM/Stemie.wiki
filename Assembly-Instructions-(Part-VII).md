## Part VII - Final connections

<P>

### Connecting the 3-channel infrared tracking module

Your robot is almost finished.  
At this moment, you need to have your robot and the following parts:  
  * 3-channel infrared tracking module (as assembled previously)
  * 2x Spacer M3 10mm
  * 2x M3 20mm Screws
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/177.jpg" width="750"></div>
<P>

To know how to assemble the 3-channel infrared tracking module, please watch the following video.
<P>

[![](https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/178.png)](https://youtu.be/3WcR_xuQA0M "")
<P>

With the tracking module assembled, you now need to connect the remaining jumper cables.  
Facing the bottom of the robot, grab the two rightmost jumper cables. These are the power cables of the tracking module.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/180.jpg" width="750"></div>
<P>

As in all other 5V powered parts, connect the **GND jumper cable to the -** side of the breadboard and the **Vcc jumper cable to the +** side of the breadboard.  
The pin designation is written on the board but, for easy assemble, please **NOTICE that the righmost pin (green jumper cable in the picture) is the Vcc and the other one (yellow jumper cable in the picture) is the GND**.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/181.jpg" width="750"></div>
<P>

After connection, arrange the cables so that they don't interfere with future wheel movement.  
**Please write down the colors of the cables connected to the R, C and L pins. You will need it some steps ahead...**
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/182.jpg" width="750"></div>
<P>

The next step is to connect the signal jumper cables to the arduino.  
To do so, take the three remaining cables from the tracking module, pass them through the hole in the bottom platform and then through the hole in the upper platform...
<P>

<TABLE>
<TR>
<TD><div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/183.jpg" width="350"></div></TD>
<TD><div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/184.jpg" width="350"></div></TD>
</TR>
<TR>
<TD><div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/185.jpg" width="350"></div></TD>
<TD><div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/186.jpg" width="350"></div></TD>
</TR>
</TABLE>
<P>

... until you reach to the arduino Nano.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/187.jpg" width="750"></div>
<P>

Remember the colors of the jumper cables connected to the tracking module? This is where you will need to know them...  
<P>

The next step is to connect them to the Arduino and you should do it according to the following table:  
<P>

| Tracking module Pin | Arduino Pin |
| ----------- | ----------- |
| L | A4 |
| C | A5 |
| R | D4 |
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/189.jpg" width="750"></div>
<P>

### Connecting the Ultrasonic sensor
<P>

Please **write down the colors of the cables connected to the ECHO and TRIG pins**.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/190.jpg" width="750"></div>
<P>

To continue, grab the two jumper cables that come out of the ultrasonic sensor, that you left unconnected in the previous steps.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/191.jpg" width="750"></div>
<P>

Pass them through the rectangular hole in the top platform...  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/192.jpg" width="750"></div>

<P>

... and connect them to the Arduino according to the following table:  
<P>

| Ultrasonic sensor Pin | Arduino Pin |
| ----------- | ----------- |
| ECHO | D7 |
| TRIG | D8 |
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/194.jpg" width="750"></div>
<P>

### Powering the breadboard

At this point, you should have only three disconnected cables in your robot.  
If you remember, in a previous step, you connected two jumper cables to the 5V and GND pins of the Arduino Nano.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/195.jpg" width="750"></div>
<P>

You need to find them and pass them through one of the holes in the bottom platform so that they can reach the Breadboard.
<P>

<TABLE>
<TR>
<TD><div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/197.jpg" width="350"></div></TD>
<TD><div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/198.jpg" width="350"></div></TD>
</TR>
</TABLE>
<P>

Make sure you connect the **GND jumper cable to the -** side of the breadboard and the **5V jumper cable to the +** side of the breadboard.  
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/199.jpg" width="750"></div>

### Connecting the LED

<P>

The last jumper cable you need to connect is the one connected to the GND pin of the RGB LED.  
Locate the cable...
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/200.jpg" width="750"></div>
<P>

... pass it through one of the holes in the bottom platform...
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/201.jpg" width="750"></div>
<P>

... and **connect it to the - side of the breadboard**.
<P>

<div style="text-align:center"><img src="https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/202.jpg" width="750"></div>
<P>

### Connecting the Buzzer module

Bla BLA BLA  
<P>
  
## Well done!! You've almost completed the assembly of your robot.

Check the following video and compare it to your robot. Try to find any visible differences.
Only one small step left to finish it.
<P>

[![](https://raw.githubusercontent.com/RobotsForSTEM/Stemie/main/wiki/images/assembly/203.png)](https://youtu.be/JZq0CbcdknM "")
<P>

|  [  Go back to part VI  ](https://github.com/RobotsForSTEM/Stemie/wiki/Assembly-Instructions-(Part-VI))   |   |



