The data from the MCP3008, an analogue to digital converter, was acquired via SPI to allow the pi to read values from the three sensors. Three input channels (CH0, CH1 and CH2) were used on the ADC with the data from the channels converted to temperature in degrees Celsius, mVolts for the pulse sensor and percentage voltage change for the moisture sensor respectively to be plotted on a GUI.
For this to work the use of a number of source and header files were made and are the following:

## Files in the Repository

**ADCreader.cpp**- this reads the analogue data and converts it into digital data. The use of three channels is shown in  this file and the data is converted to temperature, miliVolts  and percentage change of voltage for the respective channels.

**ADCreader.h**- declares the output values to be used in the window.cpp file.

**main.cpp**- provides a separate thread and uses a timer of 10ms which is used in the QTimerEvent in the window.cpp file.

**window.h**- Declaring the QT4 and QWT plots,curves, buttons and knobs to be used. Variables are declared in this file which is used in the window.cpp file.

**window.cpp**- this file makes the QT4 and QWT plots, curves, buttons and knobs. The ADC data is transferred to this file and uses the memmove() function to plot on curves. 

**Exercise.pro**- this file sets up the sources and headers to be used and ensures the correct QT library is used.

mcp3008Spi.cpp and mcp3008Spi.h is provided by this link:  
https://github.com/halherta/RaspberryPi-mcp3008Spi   
Both are required  in order for the ADCreader to work.

Comments are introduced throughout the files in the repository to guide the user in the understanding of the code.

## Required installations

The following installations are required for this project to work:

**qt4-dev-tools**

**libqt4-dev**

**libqwt-dev**

**xorg**

**xinit**

**Emacs** (or any other text editor you may prefer)