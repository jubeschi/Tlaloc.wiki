This page will host notes concerning the wireless communication between master and slave modules.

#References
 * Connecting the wireless NRF:
  * https://arduino-info.wikispaces.com/Nrf24L01-2.4GHz-HowTo
  * https://www.mysensors.org/build/connect_radio
  * https://www.youtube.com/watch?v=TBvGrB094Co
  * http://hack.lenotta.com/arduino-raspberry-pi-switching-light-with-nrf24l01/

 * The nrf library 
  * http://tmrh20.github.io/RF24/index.html

   and a usage example with PI and Arduino
  * https://www.element14.com/community/community/raspberry-pi/raspberrypi2/blog/2015/04/07/raspberry-pi-2-gpio-usage-with-nrf24l01-arduino

  on the pi we might want to use a python library for simplicity:
  * https://github.com/jpbarraca/pynrf24

  or a wrapper of the tnrh20 library:
  * https://tmrh20.github.io/RF24/Python.html

  that seems to need some modifications:
  * https://www.raspberrypi.org/forums/viewtopic.php?f=45&t=85504

  The RadioHead library though looks much simplet to use:
  * http://www.airspayce.com/mikem/arduino/RadioHead/index.html
  * BMC2835 library mist be installed: http://www.airspayce.com/mikem/bcm2835/
  * Example for the PI: http://www.airspayce.com/mikem/arduino/RadioHead/RasPiRH_8cpp-example.html
  * Python wrapper: https://github.com/exmorse/pyRadioHeadNRF24

