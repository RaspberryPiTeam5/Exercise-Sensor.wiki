# Conclusion

The purpose of this project was to provide a real-time embedded system that runs at least 100Hz sampling frequency. An exercise-sensor was chosen and shown to work well especially with the temperature sensor and the moisture sensor. The GUI utilised three separate graphs because the exercise-sensor was intended to show all three sensors working at the same time, as it would be useful to visualise the three sensors working concurrently.

# Future Work

### Pulse Sensor  
The pulse sensor needs to be optimised, it does indeed detect heart beats but not all. In order to optimise this, both the hardware and software need some slight modifications. For example, the plotting of the voltage output seems to be slow and therefore miss some heart beats which pass in a matter of milliseconds. Furthermore, perhaps a bandpass filter to eliminate any frequencies below 50Hz would be beneficial. However, a FFT would need to be done to pick out which frequencies need to be attenuated.
Different LED colours pass through the finger more easily than others. Red LEDs were shown to pass through the finger more readily in comparison to lower wavelength light such as blue LEDs. For this reason, green LEDs were used as they offered sufficient passage of light to be detected by the LDR and reducing its resistance by a reasonable degree. This allowed the obstruction of light by the passing of blood to change the resistance to a noticeable degree. Perhaps by using a different LED, or a combination of LEDs would improve the design. However, this needs to be explored further.

### GUI  
The GUI was created to visualise all the data at the same time but another improvement could be to find a better use for the pushbuttons. Currently, they display normal temperatures or extreme moist conditions, but they could be further utilised to activate/disable the plots of each individual sensor and another pushbutton that activates/disables all at once. 
In addition, presenting the data obtained in a more easily read way would be beneficial for the user. A display of the heart rate in addition to a value displayed showing the moisture and temperature would make it a great deal easier to read rather than reading from the displayed graphs.  


### Further Modifications  
The project could be extended further to monitor other areas related to exercise. For example, the project could make use of the remaining 5 input channels of the MCP3008 to be used to create weight scales, oxygen output and breathing rate monitoring. This would offer the user more detailed analysis of their exercise regime.