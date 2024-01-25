# The 2004 LCD Character Display
## Introduction
The 2005 LCD character display can show up to 4 lines of 20 characters each. Each character is defined in a 7x8 pixel matrix. The display therefore needs to have 7*8*20 pixels per row. The display is controlled by a [https://www.sparkfun.com/datasheets/LCD/HD44780.pdf](HD44780 display controller) which contains a ROM defining the pixel arrays for each character. It also has RAM space for 8 user defined characters.

![2004 LCD display](images/lcd.png)