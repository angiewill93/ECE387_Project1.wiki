For my midterm project, I used one 1602 Serial LCD Module for Arduino, one LM35 temperature sensor and one Arduino to build my embedded system. The whole project is to make a real time digital temperature meter and the working range is between 0C to 100C. The Arduino will read the signal collected by sensor and converted it as numbers shown on the LCD screen synchronously. Also the time can be shown on the screen by embedding the DS 1307 real time clock module in the system so the user will get to know the temperature in actual time. Meanwhile one speaker buzzer is hooked up to the Arduino board so that when the temperature reach to the certain level, it will alarm. After this project be finished, it can be used in daily life to monitor the room temperature or the fluid temperature.

There is a special character for the thermoresistor LM35 which is when the temperature increases by one Celsius degree, the output voltage increase by 10mV. So it's output voltage information can be converted to the temperature information and be show on the LCD screen.

The reason why I chose DS 1307 time module because it provides seconds, minutes, hours, day, data, mouth and year information precisely. It has a built-in power-sense circuit that detects power failures and automatically switches to the backup supply which keeps operation continues.

Since the outputs of my project time and temperature are all digital information, it's very convinent to collect them through wire or wireless connection automatically. And the temperature information can be only meaningful when it is measured along the time line. 




[Demon video](https://www.youtube.com/watch?v=gLSDt0fJP-A)
[Reference](https://www.arduino.cc/en/Tutorial/HelloWorld)