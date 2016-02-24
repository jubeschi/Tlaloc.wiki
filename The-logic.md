This page will host notes on the logic used to generates water pumping commands in the master module.

#The Base
First of all, to minimize the power consumption, the local modules should mostly sleep with the wireless OFF. From time to time, they wake up and ask for a command to the master. Optimizes power consumption but makes the whole less reactive in terms of time elapsed from giving and executing a command.

A command request should be something like "Should I water? If so, how much?".

The "how much" is a time period of pump activation, hence a simple number of seconds. In the simplest form, a command is a integer number: 0 means do nothing, n means activate the pump for n seconds.

#Retrieving weather forecast
https://developer.forecast.io/