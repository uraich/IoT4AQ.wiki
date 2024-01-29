# The SD card interface and the SPI bus
SPI stands for **S**erial **P**eripheral **I**nterface. For more details please see the [SparkFun tutorial on SPI](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi/all). Just like I2C, the SPI bus is a synchronous master - slave communication interface. It uses the following  signals:
|   SPI signal name      |  GPIO line on the ESP32 | extension of abbreviation | explanation                         |
|:----------------------:|:-----------------------:|:-------------------------:|:-----------------------------------:|
| SCLK                   |  GPIO 18                | Serial clock              | clock for synchronous communication |
| MOSI                   |  GPIO 23                | **M**aster **O**ut **S**lave **I**n | data line                 |
| MISO                   |  GPIO 19                | **M**aster **I**n **S**lave **O**ut  | data line                |
| CS or SS (active low)  |  GPIO 5                 | Chip Select               |                                     | 

As we can see from the table, SPI does not transmit an address for the device to be accessed but it uses a chip select instead. This allows to increase transfer speed since essentially only a shift register is needed to recuperate the serial data. SPI is used when high speed is needed as for SD cards or high resolution TFT screens.                                                 