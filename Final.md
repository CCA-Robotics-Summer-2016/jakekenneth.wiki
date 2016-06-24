Designed my Fritzing board for only half of my robot
Had to go in and manually attached all the components for the second half.

In testing my LDRs through my shield, the A0 pin is reading between 5 and 7 and seems to be unresponsive to light. I took the shield off and tested it directly in the Arduino and got the same readings.

Tested my motors using the Blink program. For the left side I used pins 7, 8, and 9. For the right side I used pins 4, 9, and 10.

`/*
  Blink
  Turns on an LED on for one second, then off for one second, repeatedly.

  Most Arduinos have an on-board LED you can control. On the Uno and
  Leonardo, it is attached to digital pin 13. If you're unsure what
  pin the on-board LED is connected to on your Arduino model, check
  the documentation at http://www.arduino.cc

  This example code is in the public domain.

  modified 8 May 2014
  by Scott Fitzgerald
 */


// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin 13 as an output.
  pinMode(8, OUTPUT);
  pinMode(7, OUTPUT);
  pinMode(9, OUTPUT);

digitalWrite(7, HIGH);
digitalWrite(9, LOW);

}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(8, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(8, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}`