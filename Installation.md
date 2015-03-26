# Installation

This page contains information for installing the software on the Arduino using Ubuntu GNU/Linux.  I'm sorry, but I am not familiar with the procedure for Apple computers.  If you are running MS Windows, I cannot help you because I don't run Windows and never will.

## Obtain the arduino_remote_io Source File

You may download it here: https://github.com/doncstokes/arduino_remote_io/raw/master/arduino_remote_io.ino

## Install the Arduino IDE

The Arduino IDE is used for compiling the source file and uploading the executable program into the Arduino UNO.  If you are using Ubuntu GNU/Linux, this installation is easy because the package exists in the default repositories.  There are several ways to install it and I will describe a few below.

### Install the Arduino IDE Using the Ubuntu Software Center

This is technique used by casual users to install any software.  Open the Ubuntu Software Center from the icon on the task bar.  In the search field search for "Arduino IDE".  You should see an item appear for the Arduino IDE.  Select it and click the "Install" button.

### Install the Arduino IDE Using the command line

If you are not afraid to use the command line, you can use this command:

```
sudo apt-get install arduino arduino-core
```

You will be prompted for the administrator password because installing software on a GNU/Linux machine is a privilege.

## Start the Arduino IDE

The name of the Arduino IDE executable is "arduino".  Start it the same way you would for any other application (Icon on the task bar, HUD, command line, ...).  The first time you start it, you will probably need to adjust a few settings.  Use the Tools/Board menu item and select the "Arduino UNO".  I am assuming you have an Arduino UNO.  The remote IO program may work on other types of Arduinos, but I have not tried it.  The program would probably need some tweaking for pin differences.

## Upload the aurduino_remote_io executable into the Arduino UNO

Once you have started the Arduino IDE, select the File/Open menu item and navigate to the arduino_remote_io.ino file from the first step and open it.  If the IDE tells you the arduino_remote_io.ino file needs to be in a directory named arduino_remote_io, it will offer to move it - let it.  Now you should see the source code in the IDE.  