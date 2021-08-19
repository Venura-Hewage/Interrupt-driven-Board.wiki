Welcome to the Interrupt-driven-Board wiki!


This is an Arduino based project. A Laser Trip Wire is utilized in this project using a Laser diode and LDR(Light dependent Resistor). We are able to measure  light intensity with the LDR and therefore able to  create a threshold where when the light intensity becomes lower than the threshold we are able to sound of an alarm. Off course the Laser diode is required to keep a constantly high light intensity, as a result of this we only need to cover the laser beam with our hand in order to block the laser beam from reaching the LDR which results in a dramatic drop in the light intensity and therefore dropping below a preset threshold.

The Alarm system consists of LED light and Buzzer which triggers when the light intensity drops below our preset threshold. A Button that is mounted on our circuit can be used to turn off this alarm through an external interrupt that is in our program, this interrupt is able to execute immediately interjecting whatever code the microcontroller was executing.  
