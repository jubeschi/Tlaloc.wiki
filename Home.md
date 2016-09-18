Welcome to the Tlaloc wiki!

# Introduction
Tlaloc is a project that supports the implementation of a smart irrigation system for spare time gardeners.
Automate the watering process with control over frequency and amount of water taken from a reservoir.

# Overview
![Overview](https://github.com/jubeschi/Tlaloc/blob/master/images/highlight.png)

# Local pumping module
It must scale, so low cost and low power. Must retrieve pumping commands through wireless communication. A pumping command should contain the duration of the activation of the pump.
To reduce the power consumption the local module will mostly sleep, and from time to time poll the master to check and retrieve a pumping order. 
Ideally should be able to notify the master module in case of problem with the pumping system [Issue#2](https://github.com/jubeschi/Tlaloc/issues/2) or when the water level in the reservoir goes below a certain threshold.

The option to measure the soil moisture has been ruled out due to the cost of a reliable sensor and its added value in the overall project.

## Blocks
* DC motor pump driver
 * circuit that drives the motor through PWM or with a Relay
* Battery
 * to aliment the DC motor pump (6>V?).
 * to aliment the IC (5V)
* Pump
 * low cost water pump
 * prototyping with [RS 360 SH](http://www.robotstorehk.com/motors/doc/rs_360sh.pdf)
* Wireless comm
 * to retrieve pumping orders  (duration)
 * prototyping with [nRF24L01+](http://www.nordicsemi.com/eng/Products/2.4GHz-RF/nRF24L01P), [(item)](http://www.aliexpress.com/item/10PCS-PCS-LOT-nrf24l01-power-strengthen-edition-2-4g-wireless-module-nrf24l01-module/817000009.html)
* IC 
 * Arduino nano, mini or just an ATmega328
 * Sleeps until woken up by the master module with an irrigation order

### Relay module
* http://www.ebay.com/itm/5V-10A-one-1-Channel-Relay-Module-With-optocoupler-For-PIC-AVR-DSP-ARM-Arduino-/310636242802
* https://www.ghielectronics.com/downloads/man/20084141716341001RelayX1.pdf

# Master Module

## Blocks
* Rasperry Pi
 * Sets the frequency and duration of the irrigation. Wakes up remote modules and send them the irrigation orders (duration) based on a predefined algorithm that aggregates temperature, humidity and sunlight information.
 * prototyping with  [Raspberry Pi 1 model B revision 2] (http://pi4j.com/pins/model-b-rev2.html)

* Power
  * Solar energy (?)

* Wireless comm
 * to receive pumping orders with speed and duration
 * prototyping with [nRF24L01+](http://www.nordicsemi.com/eng/Products/2.4GHz-RF/nRF24L01P), [(item)](http://www.aliexpress.com/item/10PCS-PCS-LOT-nrf24l01-power-strengthen-edition-2-4g-wireless-module-nrf24l01-module/817000009.html)
  * [Development library] https://github.com/jubeschi/Tlaloc/wiki/Wireless-communication

---

# References
* General
  * http://www.mysensors.org/about/
  * http://www.blynk.cc/ (mobile client development)
  * A nice instructional video on prototyping something similar: https://www.youtube.com/watch?v=l4GPRTsuHkIAAAA

* Power consumption
 * about powering and sleeping a pro mini
http://www.home-automation-community.com/arduino-low-power-how-to-run-atmega328p-for-a-year-on-coin-cell-battery/

* Wireless communication
 * Arduino to RP with nRF

http://www.homautomation.org/2014/06/11/communicating-from-low-power-arduino-to-raspberry-pi-via-nrf24l01/

http://hack.lenotta.com/arduino-raspberry-pi-switching-light-with-nrf24l01/

https://arduino-info.wikispaces.com/Nrf24L01-2.4GHz-HowTo