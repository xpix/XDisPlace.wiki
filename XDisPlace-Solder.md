_At this time, it's only an project draft. I want to list all founded tips & articles about this topic_

# Description

The idea behind, use [Heat elements](http://www.aliexpress.com/snapshot/7331536931.html)(up to 200°) and control them via a ESP8266. This little guy will read the temperature and control via [SSD](http://www.ebay.de/itm/351584833428)(25A) the heater a kind off this graph. *In short a PID Controller for Solder Reflow process...*

[Reflow Controller via BT](http://andybrown.me.uk/2015/07/12/awreflow2)

[Solder Paste 140°](http://www.ebay.com/itm/321616069578)

![Temperature Graph](http://g02.s.alicdn.com/kf/HTB1fkPHGpXXXXaIXVXXq6xXFXXXA/200470886/HTB1fkPHGpXXXXaIXVXXq6xXFXXXA.jpg)

[Solder paste 180°](http://www.ebay.de/itm/191738300902)


# Parts and Tools:
* [Heat elements](http://www.aliexpress.com/snapshot/7331536931.html)
* [Solder paste 180°](http://www.ebay.de/itm/191738300902)
* [Solder Paste 140°](http://www.ebay.com/itm/321616069578)
* [NodeMcu](http://www.ebay.de/itm/381303446767)
* [PT100 Temperature Sensor](http://www.ebay.de/itm/290337098394)
* [Power Supply 12V/10A](http://www.ebay.de/itm/361388568624)
* [MAX6675 Type K Thermocouple Temperature Sensor Module](http://www.ebay.com/itm/MAX6675-Type-K-Thermocouple-Temperature-Sensor-Module-SPI-Interface-For-Arduino-/131609531921)

# Code
Set a JSON Server and get and set the temperature. Get temperature via PT100 Sensor on a Analog pin, exists only on the new modules:  http://www.instructables.com/id/ESP8266-ADC-Analog-Sensors/


The set methode, will power up the SSD via Digital Pin (on/off) and measure the temperature with [http://www.ebay.com/itm/131609531921](this module). Hold ths temperature until to next "set" command.

Chilipeppr will poll every 10 seconds via get and care about the graph.

[Code example to read a PT100](http://www.instructables.com/answers/ESP8266-wifi-module-data-logger/#CGBKECJI2BR9Z7I)
[PID Temperature Controller](http://forum.arduino.cc/index.php?topic=375531.0)

# Driver ESP8266
* [max6675](https://github.com/eadf/esp8266_max6675)
* [**EASY:** Wiring MAX6675 on ESP12](http://www.14core.com/wiring-thermocouple-max6675-on-esp8266-12e-nodemcu/)
* [**Adafruit LIB MAX6675**](https://github.com/adafruit/MAX6675-library)

# Sources
* [**Arduino Reflow Controller**](https://github.com/0xpit/reflowovencontroller)
* [Reflow PCB with BT & Atmega8L and Code](http://andybrown.me.uk/2015/07/12/awreflow2)
* [More simple Reflow controller](https://github.com/rocketscream/Reflow-Oven-Controller/blob/master/reflowOvenController.ino)
* [Very simple Reflow Controller](https://github.com/Ttl/reflow-controller/tree/master/software/microprocessor)
* [ControlLeo](https://github.com/engineertype/ControLeo2/tree/master/ControLeo2)
