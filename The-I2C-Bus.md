# The I2C Bus
## Introduction
While the PMS5003 uses an **asynchronous** serial line, formally used to connect dumb terminals to a computer, and which uses start and stop bits for synchronization, the I2C bus uses an extra clock line and is therefore **synchronous**. 
I2C (the Inter Integrated Circuit) protocol was invented by Philips in the early 1980's. Explaining all the details of how I2C works exceeds the scope of these lectures. For more information you may read the [Sparkfun tutorial on I2C](https://learn.sparkfun.com/tutorials/i2c/all).
I2C is a master-slave protocol, where the master, in our case the ESP32 CPU, initiates the data transfer.

In the hardware kit for the workshop we have two I2C slave devices: The DS1307 RTC (**R**eal **T**ime **C**lock) uses I2C and the 2004-LCD display is equipped a PCF8574 remote 8-bit I/O expander.
## The I2C protocol
I2C uses 4 connections:
* Vcc and GND
* SCL: a clock line
* SDA: a data line
The diagram below shows a data transfer on the I2C bus:
![I2C protocol diagram](images/I2C_Basic_Address_and_Data_Frames.png)