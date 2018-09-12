# Controllers

* Interconnected with Micro USB cable (OTG on Raspberry Pi side, MicroUSB on Galaxy Note side)

### Raspberry Pi Zero 

* 1 GHz single core, 512 MB RAM 
* Micro SD card storage, size?
* With mounted Pi In The Sky module (<https://store.uputronics.com/index.php?route=product/product&path=62&product_id=96>)
* Weight: 60g

### Samsung Galaxy Note 4

* 'Coz I got spare
* Will it last?
* How to position it (camera, GPS, sensors, microUSB cable...)?
* Dimensions: 153.5 x 78.6 x 8.5 mm
* Weight: 176 g

# Camera

* At least two cameras
* Positions (from most to least important):
  * Down (Earth) facing
  * Side (horizon) facing
  * Top (balloon) facing
  * 45° angle between down and side (this one could be hard to position)
  * More side (horizon) facing
* Hot to solve fogging?

### Raspberry Pi Camera Module

* V2.1
* 3280 x 2464 image, ~~or 1080p/30fps video~~
* Use wide-angle lens

### Samsung Galaxy Note 4 rear camera

* 5312×2988

# GPS

* For tracking during flight and recovery
* There is GPS in Galaxy Note, will it work in high altitudes?
  * Probably yes: <http://nightcrewlabs.com/projects/gilroy-ca/>, <https://web.stanford.edu/group/scpnt/gpslab/pubs/papers/Reid_IONGNSS_2011_CommercialGPSintheStratosphere.pdf>
  * Tested in airplane around 11km, got position pretty fast
  * Supports GPS and Glonass
* UBlox GPS receiver on Pi In The Sky (probably model [MAX-M8C](https://www.u-blox.com/sites/default/files/MAX-M8-FW3_DataSheet_%28UBX-15031506%29.pdf))
  * Should work up to 50km
  * Maybe replace antenna with something better? However, MAX-M8C probably supports only passive antenna (no external power supply)

# Radio

* Transmission of position, (at least) some pictures and some sensor data during flight
* Transmission of position should be over two independent transmitters (preferably completely different technologies)
* RTTY module on Pi In The Sky
  * 434Mhz Radiometrix MTX2 RTTY radio
* LORA module on Pi In The Sky
  * Maybe useful also for tracking (by measuring signal strength from directional antenna from ground station)?
  * May have bad/no signal after landing
  * ISM band 433 MHz
  * Probably model [HopeRF RFM98W-433S2](www.hoperf.com/upload/rf/RFM95_96_97_98W.pdf)
  * Antenna?
  * Range?
* GSM / 3G / 4G
  * In USA use of GSM (or cell phones in general) is not allowed any time not touching the ground, as per FCC 22.925
  * Ban on mobile phones in aircraft have been lifted in EU, is there any specific regulation for balloons?
  * May have bad/no signal in high altitudes - actual height may vary, but don't expect connection above 3km
* APRS
  * Pi In The Sky board (maybe?) contains it, but I WON'T use it as I don't have required radioamateur license
* SPOT tracer?
  * <https://www.findmespot.com/>
* Sigfox?
  * <https://www.simplecell.sk>
  * Really small messages with really small rate, only if I manage to get special deal

# Sensors

* Temperature
  * External - outside temperature might me less than -50 °C at 10km
     * DHT22 is not recommended, it won't read lower than -55 °C
  * Internal - sensor on Pi In The Sky board
  * Raspberry Pi Zero CPU temperature
  * Galaxy Note Battery temeperature
* Pressure
  * Galaxy Note has LPS25H sensor - 260 to 1260 mbar - useful only up to cca 10 km (per specifications)
* Humidity ?
* Acceleration / gyroscope
  * Galaxy Note has ICM20610 sensor
* Magnometer ?
  * Galaxy Note has AK09911C sensor
  * Is there any use to this information?

# Power

* Powerbank or AA battery pack?
* Pi In The Sky contains 0.5A power regulator with input voltage 1.4V to 5.5V 
* How long will internal Galaxy Note battery last? Gotta test it with GPS, GSM, camera and sensor readings on
