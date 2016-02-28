This page will host notes on the logic used to generates water pumping commands in the master module.

#The Base
First of all, to minimize the power consumption, the local modules should mostly sleep with the wireless OFF. From time to time, they wake up and ask for a command to the master. Optimizes power consumption but makes the whole less reactive in terms of time elapsed from giving and executing a command.

A command request should be something like "Should I water? If so, how much?".

The "how much" is a time period of pump activation, hence a simple number of seconds. In the simplest form, a command is a integer number: 0 means do nothing, n means activate the pump for n seconds.

The master has to keep a list of local modules. Each module, depending on the attached vases, will have a predefined setting. E.g. for module 1 water 10 seconds each day. A simple vector of integer will do the job. Each time the module takes the order and water successfully, it empties his corresponding line in the vector of the master.

#Master logic
The master logic runs on a webserver hosted on the pi and powered by [flask](http://flask.pocoo.org/).

The master can be controlled by any web client through a [RESTful API](http://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask).

The master also has to listen for slave requests coming wirelessly on the GPIO pins.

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