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
