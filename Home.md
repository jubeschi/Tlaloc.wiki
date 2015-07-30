Welcome to the Tlaloc wiki!

# Introduction
Tlaloc is a project that supports the implementation of a smart irrigation system for spare time gardeners.

# Overview
![Overview](https://github.com/jubeschi/Tlaloc/blob/master/images/highlight.png)

# Local pumping module
It must scale, so low cost and low power. Must receive pumping commands through wifi communication. A pumping command should contain speed and duration.
Ideally should be able to notify the master module in case of problem with the pumping system [Issue#2](https://github.com/jubeschi/Tlaloc/issues/2)

## Blocks
* DC motor pump driver
 * circuit that drives the motor speed through PWM
 * https://github.com/jubeschi/Tlaloc/blob/master/images/DC%20Motor%20Driver_schema%20v0.2.png
* Pump Battery
 * to aliment the DC motor pump
* Pump
 * low cost water pump
* Wifi comm
 * to receive pumping orders with speed and duration
* IC 
 * Arduino nano, mini or just an ATmega328