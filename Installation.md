# Installation

This page contains information for installing the software on the Arduino using Ubuntu GNU/Linux.  I'm sorry, but I am not familiar with the procedure for Apple computers.  If you are running MS Windows, I cannot help you because I don't run Windows and never will.

## Obtain the arduino_remote_io Source File

You may download it here: https://github.com/doncstokes/arduino_remote_io/raw/master/arduino_remote_io.ino

## Install the Arduino IDE

The Arduino IDE is used for compiling the source file and uploading the executable program into the Arduino UNO.  If you are using Ubuntu GNU/Linux, this installation is easy because the package exists in the default repositories.  There are several ways to install it and I will describe a few below.

### Install the Arduino IDE Using the Ubuntu Software Center

This is the technique used by casual users to install any software.  Open the Ubuntu Software Center from the icon on the task bar.  In the search field, enter "Arduino IDE".  You should see an item appear for the Arduino IDE.  Select it and click the "Install" button.

### Install the Arduino IDE Using the command line

If you are not afraid to use the command line, you can use this command:

```
sudo apt-get install arduino arduino-core
```

You will be prompted for the administrator password because installing software on a GNU/Linux machine is a privilege.

## Start the Arduino IDE

Before you start the Arduino IDE, connector your Arduino UNO to your computer with a USB cable.  This cable provides communication and power for the Arduino UNO.  The name of the Arduino IDE executable is "arduino".  Start it the same way you would for any other application (Icon on the task bar, HUD, command line, ...).  The first time you start it, you will probably need to adjust a few settings.  Use the Tools/Board menu item and select the "Arduino UNO".  I am assuming you have an Arduino UNO.  The remote IO program may work on other types of Arduinos, but I have not tried it.  The program would probably need some tweaking for pin differences.  The Tools/Serial Port menu item specifies which serial port to use.  On my Ubuntu GNU/Linux system, the device is /dev/ttyACM0.

## Upload the aurduino_remote_io executable into the Arduino UNO

Once you have started the Arduino IDE, select the File/Open menu item and navigate to the arduino_remote_io.ino file from the first step and open it.  If the IDE tells you the arduino_remote_io.ino file needs to be in a directory named arduino_remote_io, it will offer to move it - let it.  Now you should see the source code in the IDE.  Use the File/Upload menu item to compile and transfer the executable to the Arduino UNO.  If it worked, you should see a message that says "Done uploading".  Hopefully, you will see no errors.  If you do, one cause may be trouble communicating with the Arduino UNO board.  Sometimes, I use a terminal program to communicate with the Arduino UNO.  If I forget to close it, the port is owned by the terminal program and the IDE cannot access it.  The solution is to simply close the terminal program and retry the operation in the IDE.
If you are getting an access denied error when trying to upload on Linux, you might not have permission to access the port.  A remedy for this is to be sure your user has been added to the "dialout" group.  I know this is technical, but it keeps systems secure.
I am hoping you will not have any problems with this, but if you do, try a Google search with your error.  I have had great luck with it.

## Testing Remote IO with Arduino IDE

The Arduino IDE has a built-in serial terminal.  To access it, use the Tools/Serial Monitor menu item to open the monitor window.  This window displays the name of the port connected to the Arduino UNO.  On my system, it is /dev/ttyACM0.  Yours may differ. The baud rate is configured at the bottom of the window.  It needs to be 115200 baud. In this window, there is an edit field at the top.  Use this edit field to send a command to the remote IO.  Try entering "R;" without the quotes.  After typing the command, press the ENTER key on the keyboard or press the "Send" button on the window.  Under the edit field, there is a text box with the responses received from the Arduino UNO.  You should see something like "R111111;" without the quotes.  If you did, congratulations - it's working!  Go ahead and try some of the other [commands](Commands).

## Experimenting with a Terminal

The Arduino Serial Monitor works great for testing the remote IO as described above.  Once the program is uploaded into the Arduino UNO, you don't need the Arduino IDE anymore.  You can use a simple terminal program instead.  I use minicom from the command line.  You will probably need to install it.  This is simple; just install it the same way you did with the Arduino IDE.  I start it with the following command:

```
minicom -D /dev/ttyACM0 -b 115200
```

Minicom is is not extremely user friendly, but it works well.  You will notice there is no menu displayed.  To see the menu, type control-A, then Z.  From the menu, you can type the letter of the item you want, like X to exit.  As a shortcut, you can skip the menu when exiting by typing control-A then X.  If you have minicom working, try some [commands](Commands) and examine the responses.

## What Next?

This is up to you.  You could write an application that controls the remote IO over the serial port.  Or, you could look at the Arduino Remote IO source code, figure out how it works, and suggest improvements.  I think the best thing you can do is show this to a young person and get them excited about how computers work.  Young people need to understand inventing something with a computer can be more fun than playing computer games.