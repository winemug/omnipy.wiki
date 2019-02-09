# Hardware Requirements

You need to have the following hardware in order to run omnipy:

## Omnipod System

Original Omnipod and a PDM (Personal Diabetes Manager)

Omnipod DASH is NOT compatible with this implementation

## RileyLink

The RileyLink should be running with firmware v2.2 or above.

It is my understanding that new orders are shipped with newest firmware, please check with the supplier about the firmware you are getting. If you already have a RileyLink and not sure which firmware version you have, you can use (this tool - link to be added) to check the firmware version.

### CC-Debugger (optional)

If your firmware is out of date, you can use the [CC-Debugger](http://www.ti.com/tool/CC-DEBUGGER) to update the firmware (instructions - link to be added). I can also do this for you; but consider the shipment time and costs as I'm located in Switzerland and customs can be expensive.

## A Raspberry Pi 3 Model b or b+ or a Raspberry Pi Zero W

If you are not going to use the raspberry pi for anything else, I strongly suggest the pi zero w. It is significantly smaller and uses way less power.

Note the W at the end of raspberry pi zero's name is important, as this indicates wireless connectivity.

### Raspberry Pi case

A case is not an absolute necessity but without a case there is a high chance that you will break something either physically or by creating a short-circuit inadvertently.

### Micro USB Battery charger

This is needed for the raspberry pi. If you opt for the Pi Zero, a slim charger would go a long way.

### Micro SD Card

At least 4gb. Better if you opt for a high speed card and more capacity.

### Micro SD Reader/Writer

This is required so you can create the operating system for the raspberry pi.

## Android Phone

The phone needs to be running Android Marshmallow (6.0) or above.

# Software Requirements

No commercial software is required to build and run omnipy, but you will need a computer with Linux/Windows or MacOS to connect to the Android Phone and the Raspberry Pi (though you can also attach a monitor/mouse/keyboard to it)

You'll need:

* [Android Studio](https://developer.android.com/studio/)
* [Raspbian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian/)
* A secure shell client (e.g. ssh on Linux/MacOS, [putty](https://www.putty.org/) on Windows)