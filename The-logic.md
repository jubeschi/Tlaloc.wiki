This page will host notes on the logic used to control master and slave modules.

#Introduction
First of all, to minimize the power consumption, the local modules should mostly sleep with the wireless OFF. From time to time, they wake up and ask for a command to the master. Optimizes power consumption but makes the whole less reactive in terms of time elapsed from giving and executing a command.

A command request should be something like "Should I water? If so, how much?".

The "how much" is a time period of pump activation, hence a simple number of seconds. In the simplest form, a command is a integer number: 0 means do nothing, n means activate the pump for n seconds.

The master has to keep a list of local modules. Each module, depending on the attached vases, will have a watering period associated to it that should be easily configurable. E.g. for module 1 water 10 seconds each day.

#Master logic
The master logic runs on the pi and is made of:

  * A file (JSON format) where the status of the system is kept

  * An HTTP server powered by [flask](http://flask.pocoo.org/). This is used to control the master with any web 
any web client through a [RESTful API](http://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask).

  * A server that listen on the radio channel to serve slave requests

  * A cron job that takes care of resetting each day the system for a new watering cycle.

#Initialization
Create an empty vector.

##HTTP Interface



#Working with JSON files
https://dzone.com/articles/python-reading-json-file

#Retrieving weather forecast
https://developer.forecast.io/

https://github.com/dvdme/forecastiopy