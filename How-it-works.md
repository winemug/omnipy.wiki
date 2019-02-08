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

-tba-