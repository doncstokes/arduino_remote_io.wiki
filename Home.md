#Welcome to the arduino_remote_io Project Wiki!

This project has developed a program that runs in the Arduino UNO which allows the Arduino to provide remote input / output (I/O).  This is valuable because contemporary PCs lack any I/O pins.  (These were available in the past as part of the parallel printer interface.)

Once this program is uploaded to the Arduino, the host computer can communicate with it over a serial port or USB port.  The program implements a simple ASCII command/response protocol.

You can experiment with the protocol by starting a terminal program (or use the Arduino IDE monitor) and sending the command "R;" (without quotes).  You should see a response like "R111111;" followed by a carriage return and newline.  Each one digit in this example is the state of digital input pins 2 through 7 (pulled up).  White space between commands such as newlines or spaces is ignored.  Reading the voltage on analog pin 0 can be accomplished by sending the command "A0;".  The response is an "A" followed by the pin number followed by ASCII digits representing an integer between 0 and 1023 (inclusive).  1023 is equivalent to 5.0 volts.

There are many more commands available.  These are documented at the top of the source code file.  I plan to document all the commands in this wiki.