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
* How to solve fogging?

### Raspberry Pi Camera Module

* V2.1
* 3280 x 2464 image, ~~or 1080p/30fps video~~
* Down (Earth) facing, at least 10cm from the base of the antenna

### Samsung Galaxy Note 4 rear camera

* 5312×2988
* Side (horizon) facing

### Other cameras

* No unused USB port left, so USB webcam is not an option
* I2C camera, max. resolution 640x480, [OV7670 chipset](https://www.aliexpress.com/item/OV7670-30FPS-VGA-Camera-Module-SCCB-interface-compatible-with-I2C-interface-Acrylic-Bracket-Plastic-Case-for/32874854503.html?spm=2114.search0104.3.3.30a71945kxBmGL&ws_ab_test=searchweb0_0,searchweb201602_1_10065_10068_319_317_10696_10084_453_454_10083_10618_10307_10820_10821_538_10303_537_536_10059_10884_10887_100031_321_322_10103_5735411,searchweb201603_2,ppcSwitch_0&algo_expid=cab35b03-f70e-45c9-86b3-14b03dd85baa-0&algo_pvid=cab35b03-f70e-45c9-86b3-14b03dd85baa), is it worth it? Not enough free pins on RPi!
* Independent camera (e.g. GoPro or GoPro rip-off)? No in-flight data and additional weight, but not-so-bad picture quality

# GPS

* For tracking during flight and recovery
* There is GPS in Galaxy Note, will it work in high altitudes?
  * Probably yes: <http://nightcrewlabs.com/projects/gilroy-ca/>, <https://web.stanford.edu/group/scpnt/gpslab/pubs/papers/Reid_IONGNSS_2011_CommercialGPSintheStratosphere.pdf>
  * Tested in airplane around 11km, got position pretty fast
  * Supports GPS and Glonass
  * Antenna is probably near the Power button
* UBlox GPS receiver on Pi In The Sky (probably model [MAX-M8C](https://www.u-blox.com/sites/default/files/MAX-M8-FW3_DataSheet_%28UBX-15031506%29.pdf))
  * Should work up to 50km
  * Maybe replace antenna with something better? However, MAX-M8C probably supports only passive antenna (no external power supply)

# Radio

* Transmission of position, (at least) some pictures and some sensor data during flight
* Transmission of position should be over two independent transmitters (preferably completely different technologies)
* RTTY module on Pi In The Sky
  * 434Mhz Radiometrix MTX2 RTTY radio
  * Antenna? (SMA connector on Pi In The Sky is closer to GPIO pins) <https://ukhas.org.uk/guides:payload_antenna>
* LORA module on Pi In The Sky
  * Maybe useful also for tracking (by measuring signal strength from directional antenna from ground station)?
  * May have bad/no signal after landing
  * ISM band 433 MHz
  * Probably model [HopeRF RFM98W-433S2](https://github.com/sparkfun/ESP32_LoRa_1Ch_Gateway/blob/master/Documentation/RFM95_96_97_98W.pdf)
  * Antenna? (SMA connector on Pi In The Sky is closer to power connector) <https://ukhas.org.uk/guides:payload_antenna>
  * Range?
* GSM / 3G / 4G
  * In USA use of GSM (or cell phones in general) is not allowed any time not touching the ground, as per FCC 22.925
  * Ban on mobile phones in aircraft have been lifted in EU, is there any specific regulation for balloons?
  * May have bad/no signal in high altitudes - actual height may vary, but don't expect connection above 3km
  * Data usage: ~2KB per status message + ~200KB per image -> two transmissions per minute = 24MB per hour
* APRS
  * Pi In The Sky Zero board doesn't contain it and also I CAN'T use it as I don't have required radioamateur license
* SPOT tracer?
  * <https://www.findmespot.com/>
* Sigfox?
  * <https://www.simplecell.sk>
  * Really small messages with really small rate, only if I manage to get special deal

# Sensors

* Temperature
  * External - outside temperature might me less than -50 °C at 10km
     * BMP280, range: -40°C to 80°C, connected to RPi (I2C - yellow VCC to PIN1, green GND to PIN6, blue SCL to PIN5, purple SDA to PIN3)
  * Internal - sensor on Pi In The Sky board
  * Raspberry Pi Zero CPU temperature
  * Galaxy Note Battery temperature
* Pressure
  * Galaxy Note has LPS25H sensor - 260 to 1260 hPa - useful only up to cca 10 km (per specifications)
  * BMP280, range: 300 to 1100 hPa
* Humidity
  * BMP280, range: 0% to 100%
* Acceleration / gyroscope
  * Galaxy Note has ICM20610 sensor
* Magnetometer
  * Galaxy Note has AK09911C sensor

List of sensor available on Galaxy Note 4:
```
Sensor name="ICM20610 Acceleration Sensor", vendor="Invensense", version=1, type=1, maxRange=39.2266, resolution=0.0011971008, power=0.25, minDelay=5000 
Sensor name="ICM20610 Gyroscope Sensor", vendor="Invensense", version=1, type=4, maxRange=34.906586, resolution=0.0010652645, power=6.1, minDelay=5000 
Sensor name="ICM20610 Gyroscope sensor UnCalibrated", vendor="Invensense", version=1, type=16, maxRange=34.906586, resolution=0.0010652645, power=6.1, minDelay=5000 
Sensor name="AK09911C Magnetic field Sensor", vendor="Asahi Kasei Microdevices", version=1, type=2, maxRange=2000.0, resolution=0.06, power=6.0, minDelay=10000 
Sensor name="AK09911C Magnetic Sensor UnCalibrated", vendor="Asahi Kasei Microdevices", version=1, type=14, maxRange=1200.0, resolution=0.06, power=6.0, minDelay=10000 
Sensor name="LPS25H Barometer Sensor", vendor="STMicroelectronics", version=1, type=6, maxRange=1013.25, resolution=1.0, power=1.0, minDelay=180000 
Sensor name="TMG399X Proximity Sensor", vendor="AMS, Inc.", version=1, type=8, maxRange=8.0, resolution=8.0, power=0.75, minDelay=0 
Sensor name="TMG399X RGB Sensor", vendor="AMS, Inc.", version=1, type=5, maxRange=60000.0, resolution=1.0, power=0.75, minDelay=200000 
Sensor name="SAMSUNG Step Detector Sensor", vendor="Samsung Inc.", version=1, type=18, maxRange=1.0, resolution=1.0, power=0.3, minDelay=0 
Sensor name="SAMSUNG Step Counter Sensor", vendor="Samsung Inc.", version=1, type=19, maxRange=100000.0, resolution=1.0, power=0.3, minDelay=0 
Sensor name="SAMSUNG Significant Motion Sensor", vendor="Samsung Inc.", version=2, type=17, maxRange=1.0, resolution=1.0, power=0.3, minDelay=-1 
Sensor name="Game Rotation Vector", vendor="Invensense", version=1, type=15, maxRange=1.0, resolution=5.9604645E-8, power=6.1, minDelay=10000 
Sensor name="Rotation Vector", vendor="Invensense", version=1, type=11, maxRange=1.0, resolution=5.9604645E-8, power=6.0, minDelay=10000 
Sensor name="MAX86902 UV", vendor="MAXIM", version=1, type=65565, maxRange=65535.0, resolution=1.0, power=1.0, minDelay=1000000 
Sensor name="Screen Orientation Sensor", vendor="Samsung Electronics", version=3, type=65558, maxRange=255.0, resolution=255.0, power=0.25, minDelay=0 
Sensor name="Orientation Sensor", vendor="Samsung Electronics", version=1, type=3, maxRange=360.0, resolution=0.00390625, power=6.0, minDelay=10000 
Sensor name="Gravity Sensor", vendor="Samsung Electronics", version=3, type=9, maxRange=19.6133, resolution=5.9604645E-8, power=6.0, minDelay=10000 
Sensor name="Linear Acceleration Sensor", vendor="Samsung Electronics", version=3, type=10, maxRange=19.6133, resolution=5.9604645E-8, power=6.0, minDelay=10000
```

# Power

* Powerbank or AA battery pack?
* Pi In The Sky contains 0.5A power regulator with input voltage 1.4V to 5.5V 
* Internal Galaxy Note battery can last more than 16 hours with GPS, WiFi, camera and sensor readings on (every 30 seconds), gotta test it also with GSM/3G

# Software

### Raspberry Pi

* Based on <https://github.com/PiInTheSky/pits>
* <https://github.com/milan-fabian/hab-perun/tree/master/pi>

### Galaxy Note 4

* Android app, running as a service - <https://github.com/milan-fabian/hab-perun/tree/master/android-app>

### Interconnection

* USB cable from Raspberry Pi (OTG port) to Galaxy Note 4
* Android Debug Bridge (adb) running on Raspberry Pi
* Communication probably via adb port-forwarding - both devices connecting to "localhost"
* Control Galaxy Note 4 charging from RPi? ~~https://android.stackexchange.com/a/169430~~ tested, not working