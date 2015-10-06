Welcome to the MBD_A2D-PIC16F73 wiki!

This project is a general purpose analog to digital converter with interface display to a 16 x 1 LCD display for the PIC16F73, what it is particular to this project is that this executions comes from a Model Based Design. The A/D conversion is modeled in a Simulink environment, from there the code is auto-generated and the interface to the LCD is just called from the main function of the application.

For test purposes and avoid A/D conversion debugging on the PIC16F73 a simulator model was created to emulate the environment of the A/D conversion, this model receives raw data corresponding to analog values and processes the data to generate a fixed point number that can be addressed to a certain locations on the LCD.

![adc1](https://sites.google.com/site/xnorlogic/home/ADC1.JPG)

The LCD setup has been left to be coded manually in the main APP code, in this case I have it set up to match the labels inside the flow chart model.

![LCD setup](https://sites.google.com/site/xnorlogic/home/LCDsetup.JPG)
