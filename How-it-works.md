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

Here's a quick example of messages posted to MQTT:
```
1549656054651|SETTEMPBASAL|4.60|0.5|
1549656054651|OK|1549656103|1882|58.050000|0.000000|8|0|1|51|[]|False|44152|1170086
1549657576903|SETTEMPBASAL|3.60|0.5|
1549657576903|OK|1549657608|1907|59.950000|0.000000|8|0|1|51|[]|False|44152|1170086
1549658431655|SETTEMPBASAL|3.70|0.5|
1549658431655|OK|1549658464|1921|60.750000|0.000000|8|0|1|51|[]|False|44152|1170086
1549658761099|BOLUS|0.50||
1549658761099|OK|1549658775|1926|61.050000|0.500000|8|2|1|51|[]|False|44152|1170086
1549659015552|SETTEMPBASAL|2.50|0.5|
1549659015552|OK|1549659050|1931|61.800000|0.000000|8|0|1|51|[]|False|44152|1170086
```

### Local connection specifics

For local connection, the android phone should connect to the Raspberry Pi over a wireless network composed of the following options:

- WiFi Direct
- Wireless Access Point on android phone
- Bluetooth Tethering on android phone

The REST-API is HTTP GET based and is not encrypted. To prevent unauthorized use, a password must be defined upon installation and the same password must be used on the Android Aps client configuration. In addition, the local network between the Raspberry Pi Host and the Android phone should be secured with WPA2 Passphrase encryption and ideally no other devices should be allowed to join.

## MQTT Server (optional)

The MQTT Server should be running on a machine with 24/7 internet access (such as a cloud provider) with a static ip address in order for SSL to work properly. It should have at a minimum client-id based authentication. Microsoft Azure and Heroku both seem to supply free MQTT Server instances to existing users, so if you're using one of these services you can take advantage of that. Other than that, there are other free providers if you google mqtt hosting.

If you're running your own server, you can install "mosquitto", which works well.

## Raspberry Pi

The raspberry pi is hosting the omnipy software.

In MQTT mode, the raspberry pi is connected to the internet and omnipy keeps a persistent connection to the MQTT server to listen for incoming requests.

In local mode, raspberry pi is running a local web server (flask) to listen for incoming requests.

omnipy verifies the current state of the pod before executing a command, to ensure that only allowed actions in that current state can be performed. It then translates the requests to the radio message/packet format understood by Omnipod and sends these over BLE to the RileyLink. The pod responds with further radio messages, which are relayed back to omnipy via RileyLink. These are then translated as responses and transmitted either to MQTT or back to the calling HTTP client.

## RileyLink
RileyLink listens for commands over a BLE connection and performs sending and receiving of data over specified frequencies and encoding.