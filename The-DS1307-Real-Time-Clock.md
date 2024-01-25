# Real Time Clocks
## Introduction
We have two Real Time Clocks (RTCs) in the system:
* an RTC integrated into the ESP32 CPU chip
* an external, battery backed-up DS1307 RTC with I2C interface
The RTC on the ESP32 is set to 1. Jan 1970 00:00:00 after each reset. If it is within reach of a WiFi network, the ESP32 RTC can be set to the correct time recovered over the Internet through NTP. (**T**he **N**etwork Time **P**rotocol) 