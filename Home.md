#Welcome to the arduino_remote_io Project Wiki!

## Remote IO Introduction

This project has developed a program that runs in the Arduino UNO which allows the Arduino to provide remote input / output (I/O).  This is valuable because contemporary PCs lack any I/O pins.  (These were available in the past as part of the parallel printer interface.)

Once this program is uploaded to the Arduino, the host computer can communicate with it over a serial port or USB port.  The program implements a simple ASCII command/response protocol.

You can experiment with the protocol by starting a terminal program (or use the Arduino IDE monitor) and sending the command "R;" (without quotes). (Be sure you are communicating at 115200 baud rate.)  You should see a response like "R111111;" followed by a carriage return and newline.  Each one digit in this example is the state of digital input pins 7 through 2 (pulled up).  White space between commands such as newlines or spaces is ignored.  Reading the voltage on analog pin 0 can be accomplished by sending the command "A0;".  The response is an "A" followed by the pin number followed by ASCII digits representing an integer between 0 and 1023 (inclusive).  1023 is equivalent to 5.0 volts.

There are many more [commands](Commands) available.

To get started see the [installation](Installation) page.