# Introduction
Thee Plantower PMS5003 is a sensor measuring the dust concentration in air. It communicates with its micro-controller over a serial line running at 9600 baud. 
The photos below show the sensor and a connection PCB that allows to easily connect the module to the ESP32.

![The PMS5003 sensor](images/pms5003_sensor.png)
![PMS5003 interface board](images/pms5003_conn.png)

## The hardware connections
The PMS5003 is connected to the ESP32 through its UART2. A UART (Universal Asynchronous Receiver Transmitter) is an interface that was formally used by external terminals. The ESP32 has 3 such UART ports. The first one (UART0) is used by the Arduino SDK for flash programming and serial communication. Serial.print() uses this UART. The second one (UART1) is used by some ESP32 CPU cards to interface to external serial RAM (PSRAM) chips. The third UART (UART2) is free for general use.

The connections are made as follows:
|PMS5003 pin number | PMS5003 pin significance | ESP32 GPIO pin number |
|:-----------------:| :-----------------------:| :--------------------:|
| Pin 1             | Vcc                      | 5V                    |
| Pin 2             | GND                      | GND                   |
| Pin 3             | Set (suspend mode)       | not used              |
| Pin 4             | Rx                       | GPIO 17               |
| Pin 5             | Tx                       | GPIO 16               |
| Pin 6             | Reset                    | not used              |
| Pin 7             | NC (not connected)       |                       |