##Installation and Setup  
Follow the following steps to install and configure the Arduino IDE to correctly compile and deploy the Calvin Software. 

###Install the Arduino IDE  
Download and install the Arduino IDE located here:
https://www.arduino.cc/en/Main/Software

###Include the Libraries  
In order to compile the code a number of libraries are required. You can install a library by copying all the library files into your Arduino install directory. Copy all the folders from the _Third Party Libraries_ folder to _C:\Program Files(x86)\Arduino\libraries_ or _C:\Users\YourName\Documents\Arduino\libraries_. You may need to remove a duplicate “Adafruit Sensor Lib”.

###Change the Board  
 If you have received the following error then you have the wrong board selected.  
> “Serial1 is not declared in this scope.”   

To change the selected board to the Arduino Mega click _Tools _> _Board _> _Arduino Mega_ or _Mega 2560_.

###Installing SD for Mega
https://learn.adafruit.com/adafruit-data-logger-shield/for-the-mega-and-leonardo