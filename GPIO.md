## Introduction
The most common interface to the outside world are **G**eneral **P**urpose **I**nput **O**utput (GPIO) lines. These provide digital signals, which can either be driven by external hardware, in which case the CPU reads the signals, or it can be driven by the CPU in, in which case it is used to control external devices.
## GPIOs on the ESP32 CPU card
There are two devices, controlled by GPIO lines, which are already installed on the ESP32 DevKit CPU. Observing the CPU card attentively will show you that there are two LEDs (**L**ight **E**mitting **D**iodes). The first one is the power LED which will light when power is applied to the board. The other one is marked "D2" indicating that it is connected to the GPIO 2 line on the CPU. Then there are 2 push buttons on the CPU card, one marked "boot", which resets the CPU when pushed, the other one marked "EN", which allows to put the CPU into flash programming mode. Usually it is not necessary to push the "EN" button because a signal on the first serial port (we will see serial ports later) can be used for this purpose. "EN" is connected to GPIO 0 and can be used by user programs when the board is in normal running mode.

![ESP32 CPU card](images/ESP32_CPU_card.png)

## The user LED
An LED is connected to the CPU like this:

![LED circuit](images/led_circuit.png)

V+ is connected to the GPIO line, which is programmed as an output (the CPU defines the voltage level on the line). When the CPU writes a logic one to the line, 3.3V will appear at V+. This means that a current is flowing through the resistor and the LED and it lights up. If the CPU writes a logic zero, then the V+ lead is set to GND level and the LED is switched off.

