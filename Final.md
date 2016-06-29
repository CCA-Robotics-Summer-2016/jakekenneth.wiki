I was so excited about designing my own circuit board with Fritzing that I accidentally made it for only half of my robot. In addition, when I flipped my board to mill the other side and drill the holes I aligned it to the wrong corner, leaving my holes about 1/32 of an inch off from their proper spots. I was still able to solder all my pins on, but it required me to make more of a "bridge" of solder to get a solid connection.
Then it was time to address the other half. I had to go in and manually attached all the components for the second half. That meant another port for an LDR, splicing in another resister for the LDR, a screw terminal for the other motor, and a few, short wire segments to connect the second half of my h-bridge to the Arduino pins. I found great satisfaction in configuring all the wires and components together nicely and making sure they were not only secure, but aesthetically pleasing.

**Testing My Board**

**LDRs**
In testing my LDRs through my shield, the A0 pin is reading between 5 and 7 and seems to be unresponsive to light. I took the shield off and tested it directly in the Arduino and got the same readings.
After closer inspection, we noticed that one of my solder joints wasn't fully connected due to my holes being slightly off on my Fritzing shield. After soldering a more thorough connection, my right side LDR connected to pin A0 worked and so did my left side LDR connected to pin A1.

**Motors**
Tested my motors using the Blink program. For the left side I used pins 7, 8, and 9 with 8 as my enable2. For the right side I used pins 4, 2, and 10 with 2 as enable1. Both worked great through my shield!

**Ultrasonic Distance Measuring Sensors**
In my first run of testing this sensor, the serial monitor read straight zeros.
I went back into the class notes and found the proper test code and switched Trig to pin11 and Echo to pin12.
It worked splendidly!

**Code**
In uploading my final code, I got the error message "'measureDistance' was not declared in this scope".
I went through and checked all my brackets and I had to add 3 brackets to close the loop.

Then I got the error "'leftDistance' was not declared in this scope". So I had to put it within the "if" loop statement. 

No more error messages now, however, I now have no motor function on the left side.

Serial Monitor was showing zero from the ultrasonic distance measuring sensor, so I switched out my sensor for a different one and got accurate readings.

It pains me to say, but I was unable to work through my coding issue and get my motors both turning before I had to leave for Sweden. However, I have every intention of getting that robot working at full capacity as soon as I get back! 