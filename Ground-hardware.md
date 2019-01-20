# LoRa receiver

* LoRa board connected to regular Raspberry Pi (<https://store.uputronics.com/index.php?route=product/product&path=61&product_id=68>)
* Running lora-gateway sofware (<https://github.com/PiInTheSky/lora-gateway>)
  * It can output received data as well as signal information through TCP port in JSON format (config ServerPort) or just raw data (=no formatting, ASCII text as received, config DataPort) - maybe useful?
* YAGI 434MHz antenna on SMA connector?

# RTTY receiver

* USB SDR dongle on regular Raspberry Pi
  * <https://ukhas.org.uk/projects:dl-fldigi:install-raspbian>
  * <http://www.pi-in-the-sky.com/index.php?id=decoding-with-dl-fldigi>
  * dl-fldigi is outputing raw data (=no formatting, ASCII text as received) on port 7322, maybe useful?
* YAGI 434MHz antenna
* Maybe similar WebApp as on Server receiver?

# Server receiver

* Server connected to internet, receiving data sent by Galaxy Note over GSM
* Java Spring WebApp, saving sensor readings into PostgreSQL and images to filesystem