# Analog Read Command

This command will read the value of one analog input pin. The response contains the pin index followed by the value (0 - 1023).  A value of 0 corresponds to 0 volts.  A value of 1023 corresponds to 5 volts.

## Command Syntax

"A" followed by the index of the analog input (0 - 5), followed by a semicolon (;).

## Response

"A" followed by a digit indicating the analog input index from the command, followed by the value (0 or 1), followed by a semicolon (;), followed by a carriage return and newline.

## Example

Read the voltage on the first analog input pin.

Command: A0;

Response: A00;

# Tip

For less than two dollars, you can purchase a TMP36 temperature sensor and connect the Vout lead to one of the Arduino UNO analog input pins.  Connect 5 volts and ground to the other two leads of the sensor (observing polarity).  Use the [Analog Read](Analog-Read-Command) command to read the temperature (you must convert the units).