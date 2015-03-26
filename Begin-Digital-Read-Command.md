# Begin Digital Read Command

This command will continuously send the same responses as the [Digital Read Command](Digital-Read-Command).  The responses are stopped with [Stop Continuous Digital Read](Stop-Digital-Read-Command) and NO OTHER COMMAND ARE ACCEPTED. 

THIS COMMAND IS NOT RECOMMENDED!  The continuous responses send a large amount of data to the host. This could cause buffering on the host and stale data may be processed.  The output from this command can be useful in a terminal window for testing hardware.

## Command Syntax

"B;"

## Response

See response for the [Digital Read Command](Digital-Read-Command).

## Example

Command: B;

Response: "B;" followed by continuous responses like the [Digital Read Command](Digital-Read-Command).
