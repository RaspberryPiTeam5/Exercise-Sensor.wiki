This page details the hardware of the PCB used in the project including a components list if you wish to create your own PCB. Two files are available on the repository which include a .sch and .brd file for the PCB.

## Circuit Diagram

Below is a schematic of the PCB created using EAGLE. the GPIO pins for the raspberry pi are shown on the upper right of the schematic.

![PCB Schematic](http://imgur.com/ZyknJ3K.png)  

As seen by the schematic, the 3.3v output was used to supply any component(s) which require a voltage source.
The moisture and temperature sensor were both created through the use of two voltage dividers with their respective output voltages linked into separate channels of the ADC, shown in Figure 1.

<img src="http://i.imgur.com/WI3jaze.png" alt="Voltage Divider">  

Figure 1 - Voltage Divider  

From the above figure, it is clear that the voltage output is dependant on the resistance of R2. In the case of both the temperature and moisture sensor, this resistance value changes depending on temperature of the thermistor and conductance between the two probes respectively.  
The thermistor used had a resistance value of 33k Ohms at 25 degrees celsius. For this reason, a value of 33K Ohm was chosen for R1 for it's voltage divider circuit. From the datasheet of the thermistor, a relationship was found between temperature and resistance of the thermistor in order to be used in the software to accurately display the temperature.  

The pulse sensor, on the other hand, makes use of the LF353 - a component which consists of two Op-amps. One makes use of the varying resistance which the LDR generates through exposure of light to change the gain of the amplifier in a non-inverting configuration. Figures 2 and 3 show the two configurations - Figure 2 showing how the LDR affects the gain and Figure 3 demonstrating the circuit used to filter out 50Hz.  


<img src="http://i.imgur.com/OtPb0wh.pngg" alt="Non-Inverting Op-amp">  

Figure 2 - Non-Inverting Amplifier

<img src="http://i.imgur.com/ZVcCYsX.png" alt="Notch Filter">  

Figure 3 - 50Hz Notch Filter using a non-Inverting Op-amp configuration


Both Figure 2 and Figure 3 are illustrated in the top schematic as the B portion and A portion of the LF353 component respectively.
An input voltage for Figure 2 was set to ~0.4v through the use of a voltage divider. The resistance of Rf was determined by the resistance of the LDR whereas R1 was fixed to a value of 33K Ohms. As less light reaches the LDR, the resistance of Rf increases, creating a higher gain and vice versa.
The output of this Op-amp (OUTB in the schematic diagram) is then fed through a secondary Op-amp (OUTA) of the LF353 acting as a 50Hz notch filter. This was used to reduce noise in order to more easily observe a pulse.


## PCB Design

The following images show the board layout of the PCB as seen with EAGLE and the PCB used with the Raspberry Pi.  


<img src="https://imgur.com/yiZJlA6.png" alt="Top & Bottom Layer combined" width="220" height="388">  

Top & Bottom Layer Combined  


<img src="https://i.imgur.com/1NsXj88.jpg" alt="Picture of the PCB used" width="250" height="330">  

Picture of the PCB used  

## List of Components

1x NSL 19M51 (LDR - Light Dependent Resistor)  
1x HLMP-CM2H-130DD (Green LED)  
1x B57891M0333+000 (Thermistor)  
2x Male-Female Pi Jumper Wires (Moisture Sensor)  

4x 68K Resistor  
3x 10K Resistor  
1x 30  Resistor  

1x 0.1uF Capacitor (Bypass Capacitor)  
2x 47nf  Capacitor  

1x LF353N  (Op-amp)  
1x MCP3008 (ADC) 

Some Male-Male Jumper Wires to connect the sensors to the PCB  