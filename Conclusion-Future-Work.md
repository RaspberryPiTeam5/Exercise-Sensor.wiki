# Conclusion

The purpose of this project was to provide a real-time embedded system that runs at least 100Hz sampling frequency. An exercise-sensor was chosen and shown to work well especially with the temperature sensor and the moisture sensor. The GUI utilised three separate graphs because the exercise-sensor was intended to show all three sensors working at the same time, as it would be useful to visualise the three sensors working concurrently.

# Future Work

The project does require some improvements in order for it to perform better. Firstly, the pulse sensor does not seem to work very well, it detects some heart beats but not all. Therefore, the hardware should be rethinked in such a way that it provides greater sensitivity. Furthermore, the use of other LED light colours could make a difference because the group initially used a red LED and found it went fully through the finger. Therefore, the LDR would find it hard to detect deviations to the light intensity due to the blood flow. Consequently, the group used a green LED which did go through the finger a lot less, but maybe utilising a blue LED that is intense enough to make it through the finger could be an improvement.

Secondly, the GUI was created to visualise all the data at the same time but another improvement could be to find a better use for the pushbuttons. Currently, they display normal temperatures or extreme moist conditions, but they could be further utilised to activate/disable the plots of each individual sensor and another pushbutton that activates/disables all at once.

Finally, the project could be extended further to monitor other areas related to exercise. For example, the project could make use of the remaining 5 input channels of the mcp3008 and be used to create weight scales. This would help the user of the system to see how their weight is changing after doing their exercises.