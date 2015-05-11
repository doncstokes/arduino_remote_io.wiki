# PWM Command

This command PWM mode for one or more output pins.

## Command Syntax

"P" followed by three digits, followed by a semicolon (;). The first digit  is the index of the output (0 - 5).  The index is the pin number minus 8.  Index 0 corresponds to pin 8 and index 5 corresponds to pin 13.  The second and third digit form a hexadecimal value for the duty cycle (00-ff). Note: pin indexes 1-3 (physical pins 9-11) are the only indexes that will work for PWM because Arduino UNO hardware limitations. Other models may differ.

## Response

"P;" followed by a carriage return and newline.

## Example

Configure output pin 3 (pin 11) for a 50% duty cycle.

Command: P380;

Response: P;