This page details the hardware of the PCB used in the project including a components list if you wish to create your own PCB. Two files are available on the repository which include a .sch and .brd file for the PCB.

## Circuit Diagram

Below is a schematic of the PCB created using EAGLE. the GPIO pins for the raspberry pi are shown on the upper right of the schematic.

![PCB Schematic](http://imgur.com/ZyknJ3K.png)  

As seen by the schematic, the 3.3v output was used to supply any component(s) which require a voltage source.
The moisture and temperature sensor were created through the use of two voltage dividers with their respective output voltages linked into separate channels of the ADC.  
The pulse sensor, on the other hand, makes use of the LF353 - a component which consists of two Op-amps. One makes use of the varying resistance which the LDR generates through exposure of light to change the gain of the amplifier in a non-inverting configuration. An input voltage for this Op-amp was set to ~0.4v through the use of a voltage divider.
The output of this Op-amp (Output B) is then fed through a secondary Op-amp of the LF353 acting as a 50Hz notch filter. This was used to reduce noise in order to more easily observe a pulse.


## PCB Design

The following images show the board layout of the PCB as seen with EAGLE and the PCB used with the Raspberry Pi.  


<img src="https://imgur.com/yiZJlA6.png" alt="Top & Bottom Layer combined" width="220" height="388">  

Top & Bottom Layer Combined  


<img src="https://i.imgur.com/1NsXj88.jpg" alt="Picture of the PCB used" width="250" height="330">  

Picture of the PCB used  

## List of Components

1x NSL 19M51 (LDR)  
1x HLMP-CM2H-130DD (Green LED)  
1x B57891M0333+000 (Thermistor)  
2x Male-Female Pi Jumper Wires (Moisture Sensor)  

4x 68K Resistor  
3x 10K Resistor  
1x 30  Resistor  

1x 0.1uF Capacitor  
2x 47nf  Capacitor  

1x LF353N  (Op-amp)
1x MCP3008 (ADC) 

Some Jumper Wires to connect the sensors to the PCB  