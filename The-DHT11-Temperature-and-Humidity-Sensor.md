## Introduction
The DHT11 is a temperature and humidity sensor using a single GPIO pin. It includes a resistive type humidity sensor and an NTC thermistor. In an NTC (**N**egative **T**emperature **C**oefficient) type thermistor the resistance decreases as temperature rises. So... for both sensors the resistance of a material, depending on the humidity in one case and on the temperature on the other, is measured. The analog values are digitized with an Analog to Digital Converter (ADC) and a processor sends the results to the CPU via a proprietary serial protocol.

To understand how precisely the DHT11 works you will have to read the [DHT11 data sheet](https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf).
Here is a photo of the DHT11 mounted on a small **P**rinted **C**ircuit **B**oard (PCB)

![DHT11 temperature and humidity sensor](images/dht11.png)

## The DHT11 serial protocol
The DHT11 uses Vcc and GND and a single GPIO data line. We use GPIO 15 for this purpose.