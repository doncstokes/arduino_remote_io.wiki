# Digital Write Command

This command sets the output level for one or more output pins.

## Command Syntax

"W" followed by pairs of digits, followed by a semicolon (;). The first digit of the pair is the index of the output (0 - 5).  The index is the pin number minus 8.  Index 0 corresponds to pin 8 and index 5 corresponds to pin 13.  The second digit of the pair is the new value for the output (0 or 1).

## Response

"W;" followed by a carriage return and newline.

## Example

Turn on output index 5 (pin 13).

Command: W51;

Response: W;

## Example

Turn off all outputs.

Command: W001020304050;

Response: W;