# Hotspot devices

Click here for [[Build instructions]]
The current prototype is based on a Raspberry Pi 2 with:
* a WiFi dongle - one of [these with the Ralink chipset](https://www.amazon.co.uk/gp/product/B00JZFT3VS/ref=oh_aui_detailpage_o01_s00?ie=UTF8&psc=1), capable of running in monitor mode
* temperature sensor - from the [Sunfounder sensor kit](https://www.sunfounder.com/starterkit/rpi/sensor-kit.html)
* humidity sensor - from the [Sunfounder sensor kit](https://www.sunfounder.com/starterkit/rpi/sensor-kit.html)
* noise sensor - from the [Sunfounder sensor kit](https://www.sunfounder.com/starterkit/rpi/sensor-kit.html)

It uses the following software:
* [airmon](http://www.aircrack-ng.org/documentation.html) - for turning the wifi dongle into monitor mode
* [tshark](https://www.wireshark.org/docs/man-pages/tshark.html) - for monitoring wifi packets
* [mosquitto](http://mosquitto.org/) - for publishing messages to the Hotspot server

When it is turned on it runs a script:  
[HotspotMonitor.sh] - which counts the number of devices looking for wifi, such as mobile phones, over a period of time, and then sends the count to...

...[hotspotmq.c] - which collects the environment data from the sensors, plus the number of wifi-seeking devices and publishes a message on Mosquitto to the Hotspot Server.

[TO DO] - hotspotmq.c will send the message via The Things Network rather than directly over MQTT.


