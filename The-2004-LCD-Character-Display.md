# The 2004 LCD Character Display
## Introduction
The 2005 LCD character display can show up to 4 lines of 20 characters each. Each character is defined in a 7x8 pixel matrix of which 5x8 are used (the other pixels provide he spacing between characters). The display therefore needs to have 7*8*20 pixels per row. The display is controlled by a [https://www.sparkfun.com/datasheets/LCD/HD44780.pdf](HD44780 display controller) which contains a ROM defining the pixel arrays for each character. It also has RAM space for 8 user defined characters.
The characters to be displayed are stored in 

![2004 LCD display](images/lcd.png)

On the top left of the photo you see a number of connection pads, ... and there are many! The module needs:
* Power lines Vcc and GND
* Eight data lines
* R/W line
* RS Register select.

This represents a lot of cabling! Fortunately an additional interface board exists, featuring a PCF8574 I2C expander board, which is essentially a shift register with I2C interface. With 2 signals (SCL and SDA) 8 bit data can be serially injected into the shift register and used in parallel.

![Back side of 2004 LCD](images/lcd_back.png)

The circuit diagram below shows the connections made by this board.

![Circuit connecting pcf8574 to Hd44780](images/pcf8574.png)