Designed my Fritzing board for only half of my robot
Had to go in and manually attached all the components for the second half.

Testing My Board

LDRs
In testing my LDRs through my shield, the A0 pin is reading between 5 and 7 and seems to be unresponsive to light. I took the shield off and tested it directly in the Arduino and got the same readings.
After closer inspection, we noticed that one of my solder joints wasn't fully connected due to my holes being slightly off on my Fritzing shield. After soldering a more thorough connection, my right side LDR connected to pin A0 worked and so did my left side LDR connected to pin A1.

Motors
Tested my motors using the Blink program. For the left side I used pins 7, 8, and 9 with 8 as my enable2. For the right side I used pins 4, 2, and 10 with 2 as enable1. Both worked great through my shield!

Ultrasonic Distance Measuring Sensors
In my first run of testing this sensor, the serial monitor read straight zeros.
I went back into the class notes and found the proper test code and switched Trig to pin11 and Echo to pin12.
It worked splendidly!

In uploading my final code, I got the error message "'measureDistance' was not declared in this scope".
I went through and checked all my brackets and I had to add 3 brackets to close the loop.

Then I got the error "'leftDistance' was not declared in this scope". So I had to put it within the "if" loop statement. 

No more error messages now, however, I now have no motor function.

Serial Monitor was showing zero from the ultrasonic distance measuring sensor, so I switched out my sensor for a different one and got accurate readings.