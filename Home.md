Welcome to the ECE387_Project1 wiki!
ECE 387 Project 1 Proposal
Jiawei Meng
For my midterm project, I plan to use one 1602 Serial LCD Module for Arduino, one LM35 temperature sensor and one Arduino to build my embedded system. What I plan to do is to make a digital temperature meter and the working range is between 0C to 100C. The Arduino will read the signal collected by sensor and converted it as numbers shown on the LCD screen synchronously. Also the time will be shown on the screen by embedding the DS 1307 real time clock module in the system so the user will get to know the temperature in actual time. Meanwhile one speaker buzzer will be hooked up to the Arduino board so that when the temperature reach to the certain level, it will alarm. After this project be finished, it can be used in daily life to monitor the room temperature or the fluid temperature. 
To drive the 1602 LCD screen, the library Liquid Crystal will be downloaded and added into the Arduino environment. Since the screen can show the information in two rows, so I plan to set the information of the real time in the first row and set the temperature information in the second row. 
Based on the user instruction of LM35 thermoresistor, I got to know that there is a linear relationship between the voltage output and the temperature. When the temperature increases by one Celsius degree, the output voltage increases by 10 mV. Based on this character, I can convert the voltage information to temperature information. 
  	To drive the DS 1307 real time module, two libraries Wire and RTClib need to be downloaded to receive the real information of month, day, hour, minute and second and let them show in one row of the screen.
Components:
•	Arduino Uno
•	1602 LCD Module
•	DS 1307 Real Time Module
•	LM35 thermoresistor
•	One 1k ohm resistor
•	Arduino Software 1.6.7
•	Speaker Buzzer Module
