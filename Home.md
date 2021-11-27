# Welcome to the time-radar wiki!

This project was built using STM32F0DISCOVERY kit. The main features of the project are:
* displaying date and time
* showing current temperature in the room
* showing current humidity in the room
* battery backup in case of a lack of power

![mainPhoto](https://user-images.githubusercontent.com/33295267/68545581-c0bd5000-03ce-11ea-9544-9cc30882926d.png)

The HD44780 LCD driver has been implemented from scratch. You can find the code in the _Src\stm32f0xx_hd44780.c_ file. The LCD is working in 8-bit mode. Two circular buffers are used to store the data until it is sent to the LCD driver - one for LCD commands and the other one for characters sent. The commands are send always on priority.

For measure of the temperature and humidity AM2302 sensor is used. You can find the code in the _Src\AM2302.c_ location.

Time and date is read from the external rtc clock (DS1307). The cheap module dedicated to arduino is used. The module contains also battery backup which is convenient in this case. There is no 32,768 kHz crystal oscillator installed on STM32F0DISCOVERY board so this was alternative for soldering the oscillator on the board. You can find the code for handling the communication with module in the _Src\rtc.c_ location.





