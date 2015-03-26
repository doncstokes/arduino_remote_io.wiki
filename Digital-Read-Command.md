# Digital Read Command

This command will read the values of all input pins.

## Command Syntax

"R;"

## Response

"R" followed by six 1s or 0s, followed by a semicolon (;), followed by a carriage return and newline.  The 1s and 0s are the values of the input pins 7,6,5,4,3,2.

## Example

Command: R;

Response: R111110;
