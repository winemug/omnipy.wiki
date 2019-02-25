# Working structure

Warning: Incomplete documentation - Partially describing outdated features of omnipy

## Android - Raspberry Pi direct communication

to_be_described

**Update Feb 13th, 2019:**
Direct communication is the only supported working model and the MQTT over internet model described below is deprecated.

## (deprecated) Using MQTT over internet
MQTT is a lightweight message transfer protocol and is usually adopted in "Internet of Things" applications. This prototype was designed to work over MQTT and the internet for various reasons, which *do not apply any more*

The advantage of using MQTT has been for parents:
* The child doesn't have to carry the android phone with her/himself.
* All Android APS functions are available remotely for controlling and monitoring.

And the obvious disadvantage:
* Requires internet connectivity at all times and stops working if there is no connection

![Communication Diagram](https://github.com/winemug/omnipy/raw/master/omnipy_comms.png)~~


# Protocol Details
## Android

A [customized version](https://github.com/winemug/AndroidAPS) of the AndroidAPS application is installed on the android phone. The software is based on the latest [AndroidAPS](https://github.com/MilosKozak/AndroidAPS) release and has only additions for Omnipod to operate as a pump.

AndroidAPS has a semi-generic pump interface, therefore Omnipod is treated just like any other supported pump.

The requests from AndroidAPS are translated on the customized version to ~either MQTT messages or~ REST-API calls. ~based on which connectivity option is selected.~ ~Both~ with ~MQTT and~ REST-API, the commands sent by AndroidAPS are blocked until a response is received or the operation times out.

The android phone should connect to the Raspberry Pi over a wireless network composed of the following options:

- WiFi Direct
- Wireless Access Point on android phone
- Bluetooth Tethering on android phone

The REST-API is HTTP GET based, it however does not utilize SSL for sake of simplifying the setup. To prevent unauthorized use, a password must be defined upon omnipy installation and the same password must be defined in the Android APS client configuration. Requests are then secured via single use tokens so without the password, the API cannot be utilized.

In addition, the local network between the Raspberry Pi Host and the Android phone should be secured with WPA2 Passphrase encryption and ideally no other devices should be allowed to join.

## Raspberry Pi

The raspberry pi is hosting the omnipy software.

~In MQTT mode, the raspberry pi is connected to the internet and omnipy keeps a persistent connection to the MQTT server to listen for incoming requests.~

In ~local~ direct mode, raspberry pi is running a local web server (flask) to listen for incoming requests.

omnipy verifies the current state of the pod and performs several checks before executing a command, to ensure that only allowed actions for a particular state can be performed. It then translates the requests to the radio message/packet format understood by Omnipod and sends these over BLE to the RileyLink. The pod responds with further radio messages, which are relayed back to omnipy via RileyLink. These are then translated as responses and sent back to the calling HTTP client (i.e. AndroidAPS).

## RileyLink
RileyLink listens for commands over a BLE connection and performs sending and receiving of data over specified frequencies and encoding.