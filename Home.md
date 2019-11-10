Welcome to the time-radar wiki!

This project was built using STM32F0DISCOVERY kit. The features of the project are:
* displaying date and time
* showing current temperature in the room
* showing current humidity in the room
* battery backup in the case of a lack of power

![mainPhoto](https://user-images.githubusercontent.com/33295267/68545581-c0bd5000-03ce-11ea-9544-9cc30882926d.png)

The HD44780 LCD driver has been implemented from scratch. You can find the code in the Src\stm32f0xx_hd44780.c file. The LCD is working in 8-bit mode. Two circular buffers are used to store the data until it is send to the LCD driver - one for LCD commands and the other one for characters sent. The commands are send always on priority.



