This page will host notes on the logic used to control master and slave modules.

#The Base
First of all, to minimize the power consumption, the local modules should mostly sleep with the wireless OFF. From time to time, they wake up and ask for a command to the master. Optimizes power consumption but makes the whole less reactive in terms of time elapsed from giving and executing a command.

A command request should be something like "Should I water? If so, how much?".

The "how much" is a time period of pump activation, hence a simple number of seconds. In the simplest form, a command is a integer number: 0 means do nothing, n means activate the pump for n seconds.

The master has to keep a list of local modules. Each module, depending on the attached vases, will have a watering period associated to it that should be easily configurable. E.g. for module 1 water 10 seconds each day.

#Master logic
The master logic runs on a webserver hosted on the pi and powered by [flask](http://flask.pocoo.org/).

The master can be controlled by any web client through a [RESTful API](http://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask).

A cron job running on the master will take care of resetting the watering command after they have been used.

The master also has to listen for slave requests coming wirelessly on the GPIO pins, probably through [interrupts](http://raspi.tv/2013/how-to-use-interrupts-with-python-on-the-raspberry-pi-and-rpi-gpio-part-3)

#Initialization
Create an empty vector.

##Interface
int addSlave(): returns the slave number when success, an error code otherwise

int setSlave(int slave, int watering): returns 0 if OK, an error code otherwise

int shouldIwater(int slave): returns 0 if no watering, the content of the vector at position slave

void resetAllSlaves(): set all the vector entries to 0




#Retrieving weather forecast
https://developer.forecast.io/

https://github.com/dvdme/forecastiopy