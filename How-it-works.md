# Working models
## Using MQTT over internet
MQTT is a lightweight message transfer protocol and is usually adopted in "Internet of Things" applications. This prototype was designed to work over MQTT and the internet for various reasons, which *do not apply any more*

The advantage of using MQTT has been for parents:
* The child doesn't have to carry the android phone with her/himself.
* All Android APS functions are available remotely for controlling and monitoring.

And the obvious disadvantage:
* Requires internet connectivity at all times and stops working if there is no connection

![Communication Diagram](https://github.com/winemug/omnipy/raw/master/omnipy_comms.png)

## Using locally
The communication mechanisms are the same as in the picture above, except there is no MQTT server and the Android device talks to Raspberry Pi directly via TCP/IP.

The disadvantage of this model for parents:
* The child also needs to carry the android phone
* Android APS can only be controlled remotely via SMS and with limitations

# Protocols and other Details

## Android

A [customized version](https://github.com/winemug/AndroidAPS) of the AndroidAPS application is installed on the android phone. The software is based on the latest [AndroidAPS](https://github.com/MilosKozak/AndroidAPS) release and has only additions for Omnipod to operate as a pump.

AndroidAPS has a semi-generic pump interface, therefore Omnipod is treated just like any other supported pump.

The requests from AndroidAPS are translated on the customized version to either MQTT messages or REST-API calls, based on which connectivity option is selected. Both with MQTT and REST-API, the commands sent by AndroidAPS are blocked until a response is received or the operation times out.

### MQTT specifics

The android phone connects to the MQTT server via the same means as it is connected to the internet, i.e. over mobile data or wi-fi.

The MQTT messages are in plain text and therefore implementing SSL/TLS security and authentication is essential.

### Local connection specifics

For local connection, the android phone should connect to the Raspberry Pi over a wireless network composed of the following options:

- WiFi Direct
- Wireless Access Point on android phone
- Bluetooth Tethering on android phone

The REST-API is simple HTTP GET based and is not encrypted. The local network between the Raspberry Pi Host and the Android phone should be secured with WPA2 Passphrase encryption and no other devices should be allowed to join.