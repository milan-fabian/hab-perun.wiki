# Controllers

### Raspberry Pi Zero 

* 1 GHz single core, 512 MB RAM 
* Micro SD card storage, size?
* W or non-W version?

### Samsung Galaxy Note 4

* 'Coz I got spare
* Will it last?
* How to position it (camera, GPS, sensors, microUSB cable...)?
* Dimensions: 153.5 x 78.6 x 8.5 mm 

# Camera

* At least two cameras
* Most important: side (horizon facing) and down (Earth facing); also interesting could be top (balloon facing), more sides or 45° angle between down and side (this one could be hard to position)
* Hot to solve fogging?

### Raspberry Pi Camera Module

* V2.1
* 3280 x 2464 image, ~~or 1080p/30fps video~~
* Use wide-angle lens

### Samsung Galaxy Note 4 rear camera

* 5312×2988

# GPS

* For tracking during flight and recovery
* There is GPS in Galaxy Note 4, will it work in high altitudes?
  * Probably yes: <http://nightcrewlabs.com/projects/gilroy-ca/>, <https://web.stanford.edu/group/scpnt/gpslab/pubs/papers/Reid_IONGNSS_2011_CommercialGPSintheStratosphere.pdf>
  * Supports GPS and Glonass
* Backup GPS connected directly to Raspberry Pi would be nice, probably with external antenna

# Radio

* Transmission of position, (at least) some pictures and some sensor data during flight
* Transmission of position should be over two independent transmitters (preferably completely different technologies)
* LORA modules?
  * Maybe useful also for tracking (by measuring signal strength from directional antenna from ground station)?
  * May have bad/no signal after landing
  * ISM band only (I don't have radioamateur license) - 433 or 868 MHz
  * Range at least 25 km
  * RFM96 module?
* GSM / 3G / 4G? 
  * In USA use of GSM (or cell phones in general) is not allowed any time not touching the ground, as per FCC 22.925
  * Ban on mobile phones in aircraft have been lifted in EU, is there any specific regulation for balloons?
  * May have bad/no signal in high altitudes - actual height may vary, but don't expect connection above 3km
* SPOT tracer?
  * <https://www.findmespot.com/>
* Sigfox?
  * <https://www.simplecell.sk>
  * Really small messages with really small rate, only if I manage to get special deal

# Pi In The Sky

* Alternative for GPS and radio
* Contains:
  * Raspberry Pi Zero board
  * 434Mhz Radiometrix MTX2 RTTY radio
  * LoRa radio
  * Temperature sensor
  * UBlox GPS receiver
  * Power regulator
* <https://store.uputronics.com/index.php?route=product/product&path=62&product_id=96> £250 including shipping
* Another Pi In The Sky with regular Raspberry Pi would be needed as receiver, total £421.67

# Sensors

* Temperature
  * External
  * Internal?
  * Raspberry Pi Zero CPU temperature
  * Galaxy Note 4 Battery temeperature
* Pressure
  * Galaxy Note 4 has LPS25H sensor - 260 to 1260 mbar - useful only up to cca 10 km (per specifications)
* Humidity?
* Acceleration / gyroscope
  * Galaxy Note 4 has ICM20610 sensor
* Magnometer?
  * Galaxy Note 4 has AK09911C sensor
  * Is there any use to this information?

# Power

* Powerbank or AA battery pack?
* How long will internal Galaxy Note 4 battery last? Gotta test it with GPS, GSM, camera and sensor readings on
