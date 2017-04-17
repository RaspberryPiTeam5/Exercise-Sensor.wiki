The data from the MCP3008, an analogue to digital converter, was acquired via SPI to allow the pi to read values from the three sensors. Three input channels (CH0, CH1 and CH2) were used on the ADC with the data from the channels converted to temperature in degrees Celsius, mVolts for the pulse sensor and percentage voltage change for the moisture sensor respectively to be plotted on a GUI.
For this to work the use of a number of source and header files were made and are the following:

## Files in the Repository

This section provides a brief overview of the files provided by the https://github.com/RaspberryPiTeam5/Exercise-Sensor repository. The files have been commented separately to assist in the understanding of each file.
 
### ADCreader.cpp 
This reads the analogue data and converts it into digital data. The use of three channels is shown in this file. 

 **Channel 0** is converted to temperature(°C) by:

• voltage0 = (a2dVal0*3.3)/float(1023)

      -Changing digital data to voltage (using the 3.3v pin)

• Resistance = -(voltage0*33000)/(voltage0-3.3) 

      - Changing the voltage to resistance (based on the thermistor in use)

• output0 =(((2.8671e-8)Resistance*Resistance)-((2.2881e-3)*Resistance)+float(70.274)) 

      - Uses the calculated resistance and incorporates a formula that calculates temperature based on the thermistor in use.

**Channel 1** is converted to miliVolts by the following:

•output1 =((a2dVal1*3.3)/float(1023))*1000 

      - Changing digital data to mV (using the 3.3v pin)

**Channel 2** is converted to a percentage voltage change:

• output2 = (-1*(voltage2-3.3)/3.3)*100 

     - Simply converts the current voltage to a percentage of the maximum (3.3V). The negative is used to enable 0% to be dry and 100% to be very moist (sweaty).

The data from the three channels is taken by Data0(), Data1() and Data2() and the numbers correspond to the channel in use. 

### ADCreader.h
 Data0(), Data1() and Data0() outputs are declared in this file and are extracted for use in the window.cpp file. 

### main.cpp
 provides a separate thread and uses a timer of 10ms which is used in the QTimerEvent in the window.cpp file.

### window.h
 Sets up the QT4 and QWT plots, curves, pushbuttons and knobs to be used with the GUI setup. The file contains variables that will be used for the pushbuttons in the window.cpp file. 

### window.cpp
This file creates the QT4 and QWT plots, curves, buttons and knobs. The GUI incorporates three plots corresponding to the three channels in use with the ADCreader. Each plot has atleast one curve associated to it, however, the temperature sensor (channel 0) has two pushbuttons that creates a line at 0°C or at 34°C (skin temperature). This data allows comparison with the individuals current skin temperature to the normal temperatures. The moisture sensor (channel 2) provides its own pair of pushbuttons that provide 0% or 100% humidity. This lets the user see how much perspiration the individual is going through after their exercise. Finally, a gain knob for the pulse sensor (channel 1) allows the user to increase the size of the pulse.
This file also communicates with the main.cpp file through the QTimerEvent. The event runs every 10ms and adds a data point from the Data0(), Data1() and Data2() into a buffer. The Memmove() function is used to shift the old data down one memory location, allowing a new data point to be added.
  
The GUI is shown in the following two images:

![Three graphs](http://imgur.com/cUe5fZJ.png)
  Three graph GUI representation


<img src="http://imgur.com/reWkQVN.png" alt="buttons" width="500" height="700">  

This graph shows the four push buttons beside their respective plots (top and bottom) and the gain knob for the middle plot


### Exercise.pro
 This file sets up the sources and headers to be used and ensures the correct QT library is used. This creates the makefile by the use of the commands "qmake" and "make".

### mcp3008Spi.cpp and mcp3008Spi.h 
provided by the following link:  
https://github.com/halherta/RaspberryPi-mcp3008Spi   
Both are required because the ADCreader.cpp file uses the functions from these files to communicate with the raspberry pi.


## Required installations

Installation of the following packages can be done by sudo apt-get install "package name".
The following installations were used for this project:

**• qt4-dev-tools**

**• libqt4-dev**

**• libqwt-dev**

**• xorg**

**• emacs** (or any other text editor you may prefer)

**• git-all**

## Running the software

**Firstly**, git clone the repository onto the Raspberry pi by doing the following:

  • git clone https://github.com/RaspberryPiTeam5/Exercise-Sensor


**Secondly**, make sure you are in the Exercise-Sensor directory. You can change path of directory through the use of the "cd". You can use "ls" to identify the files in your current directory. Make sure you see the files identified in the "files in the directory" section of this Wiki page.


**Thirdly**, build the files by using the following commands separately:

   • qmake 

   • make (note this may take up to half a minute, be patient!!)


**Finally**, run the project by doing the following command:

  • sudo startx ./Exercise

If you are successful, you will see the GUI setup identified in the pictures from this Wiki. Make sure you are connected to a monitor or television that will represent this.
