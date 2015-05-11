# Commands

Commands to the remote IO begin with a single letter, are followed by parameters, and are terminated with a semicolon (;).  Commands may have white space (space, tab, newline) between them, but not inside.  Commands always return a response back to the host.  The response begins with the command letter followed by command specific data, followed by a semicolon (;), carriage return, newline.

* R: [Digital Read](Digital-Read-Command)
* W: [Digital Write](Digital-Write-Command)
* A: [Analog Read](Analog-Read-Command)
* P: [PWM Output](Pwm-Command)
* B: [Begin Continuous Digital Read](Begin-Digital-Read-Command)
* S: [Stop Continuous Digital Read](Stop-Digital-Read-Command)
* V: [Get Version](Version-Command)