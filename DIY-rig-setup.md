A typical setup is to use a power bank (5000mah is plenty for a day) kept in a case together with pi, RileyLink and perhaps the phone. Please see the ['standard hardware setup'](https://github.com/winemug/omnipy/wiki/Standard-hardware-setup) page for a description.

An alternative, which requires basic electronics / soldering skills, but which is _not_ a requirement to use omnipy is described here. This gives a more compact pocketable setup. 

It also enables the rig battery life to be read on Nightscout and on the Wear watch. The battery measurement circuitry requires a few more components and a bit more work to fit. The instructions which follow include battery measurement but this is optional. If you don't want to include battery measurement, ignore the 'optional battery measurement' steps.

### Parts list
- Raspberry pi zero headless - widely available
- Micro SD card for pi - at least 8gb - widely available
- [LipoShim](https://shop.pimoroni.com/products/lipo-shim)
- Suitable header pins - often these come with the pi but if not you're looking for [2.54mm 2x20 double row](https://rover.ebay.com/rover/0/0/0?mpre=https%3A%2F%2Fwww.ebay.co.uk%2Fulk%2Fitm%2F123151514299)
- [RileyLink with firmware v2.2 and 433MHz antenna](https://getrileylink.org) (note if you already have one with 916MHz you can modify - see ['increasing radio range'](https://github.com/winemug/omnipy/wiki/Increasing-Radio-Range))
- Lipo - 3.7v, something of 4000mah or more, something around 50mm x 90mm, the thickness not critical - I got mine from an unwanted phone power case, but [this one is similar](https://rover.ebay.com/rover/0/0/0?mpre=https%3A%2F%2Fwww.ebay.co.uk%2Fulk%2Fitm%2F123459244137). **Important note about lipo safety:** Lipos can catch fire. You need to take particular care to ensure (a) you have the correct polarity of the lipo (there is no reliable standard for connectors or even wire colours so recommend you check with a volt meter); (b) you don't accidentally short out the lipo; and (c) that you don't pierce the lipo.
- Lipo charger module such as [TP4056 module](https://www.ebay.co.uk/itm/TP4056-USB-Li-Ion-Battery-Charger-PCB-Module-5v-1A-for-3-7v-Batt/232805629465). 
- [MCP3002](https://www.ebay.co.uk/itm/MCP3002-I-P-Dual-Channel-10-Bit-A-D-Converter-with-SPI/263481571087?epid=1634085165&hash=item3d58b9b70f:g:JBkAAOSwPypaefHW&frcectupt=true) (Only necessary if you want battery measurement included).
- [180k resistor](https://www.ebay.co.uk/itm/5-X-180K-ohm-2W-Metal-Film-Resistor-180K-2-Watt/400610158253?epid=22020185764&hash=item5d4639e6ad&enc=AQADAAAC4FjVrDbVsZ8oH%2F8PNHtt9VX4%2Fw7FZcmMuqsX8uaFEduV1jH5meWBfINCh8GiYM0iMGeVZ34EVAapXE%2BSdudR4mbiAAYHUNO2pAdbtrLtrp08ujYVlwN2xmnX9qjpvh4bRjhk9oNBfrS1KK%2BDNSRdC%2FULhg053PjtgOObCpIMYVH5f0kxg9bEnVBM3nwz9XDcU30x5RlRBpKDNGT3s85%2FnBGMQNaccEuGc%2FxYrkzwy7pUVykZKxumXWWhn3wrrHOBiLMmC2fAabvXOpL2PZ6XNJelEldqyoCzkluviTrD61p3Qf7YPKCMG%2B4mXi6slnXzTPvz0dRbhLaaXsIUoAwBnsX%2B8%2Fw3a%2Fjb71VM8N2lwGey7TXWSmnTGmdhCZL6sWWsV6bhKoh%2BOGhdbuStAkyV3QLJShqHSCRi5X9xVSs8%2FXZQwcu34yyJDVS4uwI6sx%2Bq3QlUTF6jAGyl9B9KAOPibS%2FjObGPBMRKWForw7lQNqi%2BL6zY8ExK5yWM5kkrJKmX5NNbWuz70H8oMiWd6ilNm0YOSb2jYAwIuYMWcN6RZXwizS1JorgugUZ4UuENff5wtE%2FN3DU0gwfdyOoJwfO%2Fy8xtb5QUw8BjcWJao05t%2BiigxmuAnHFYqkYh53o4VIr64HBIATByMvgk3%2FZCvKOYkAfXTcU0kNfmA0UOHJafWTLJwmnTEZdjjGdNJgb2w3%2FfP47UMuMOBid0Sr47CwjVLghjxXZu%2FT3%2Bm8fKHGdFQ6%2BRavxKXAD8F4bFvAniqbitr29rsPed0JHbV6lULDDd%2BRm53DulyX7NxzrC2FqOHvHrk0fGC1UPhY9RMJ6hNGKKO%2Fba2QdE8zC%2BVrDF679HROX36N%2FnWQVkhJpUfcxHNCv7Q1JkEUQpndlSncJXp0AvY3bkxp0idoV7KQ%2FRAZPK2H4dwni73VGhVuSsuWOI2lad7cZwbCJa7sdvuRd5R%2F%2F5bMqoP9diB%2B0RO92hJf3CAuE%3D&checksum=400610158253d156ef985ef2477db0afd394500da3b5&frcectupt=true), and a [100k resistor](https://www.ebay.co.uk/itm/5-X-100K-ohm-1W-Metal-Film-Resistor-100K-1-Watt/201883332385?epid=10020161793&hash=item2f012f2f21&enc=AQADAAAC4FjVrDbVsZ8oH%2F8PNHtt9VX4%2Fw7FZcmMuqsX8uaFEduVCEumQotyOD1RGeauTmfSvpgsGXkHYNfdlIJkpUB%2Bzcuan2w2BKyDoKd3fhTQ%2Bm6P9yd%2Fysa1JoZm03b9pJt7ZUfSkReb8HBg6wAfPmJ%2Fd1slje%2B1G%2FNO5cgC%2BmR7TIJ2Pk8GS18bEEQT879pdiR9eWUtkVS4ffY%2BDB7DKs%2BHHmlBz%2BlgY6f0To85wHEnyL3wXXDffPrbRRpf6Fg1ailEHwUsNi7TBDoOtHAeKKK6AR5%2FDBHcXNOf88%2BCnJESQMbr3Lu%2BqJG8Mr7g4cppqgsOo5arl%2B34j2fYsb6THTooIZaGUbSMCo1xXJ6UoKOGWZkw1MwDU%2FeCnOd3b2fLI%2B5GTiUjR8PskiujtO%2FsXlDZqm8Mrj%2B1Qnms1Ue1%2FKmPEaJptbK6NWPLSWn7NGaJpV8VvEAp2KTD0j4z2OoDwYb2y8cznGAbIGfFeKfO9%2BJWIHWaehd%2FZPru%2B1KqTVDCWue%2F5wtYyQ9S3h97WSaoXujfUiINbR%2BhmpkZe4SXHTV%2BA67tI1MyD8OOaIyunWDYCiTB1IqeFeK2bqbBulUDcwGK9wa4OtaTMhvV8D4FUzoihygZ6MSK%2BEuVaiKr0rp6MknbyHMoRghiKSKiDqtrENrDQ0C8C1Wjp09gT6sIVzDeZvxCruZNivyybLN7cjwB5YFfb6G%2BnP0XcSwhouLYGAkBindxK8zWBVwuZ5b8NBoCVRS18UBSWR8TizcjT58B3yUfW582TouaB4AAuExW%2FMLM%2Bcl3syIkJ3P0JPNwFMz4bnbV%2BbAmwmHepGgp5TWvsTz5gMtSNLp7MFTI5QE5qGPmBFDE8sXwgRmtviiRv3wk2dC9auu34YqlH3d4G7RKAFRpzL2tFjAOHuhaKdWfh4keHqXdhpTc%2B89duu1xVZkm%2BZRYBTSYtuqcxVBGhRMS%2BdV55xeV6%2BkJJFeqKh13giwF7wc%3D&checksum=201883332385ab3c2490c4734cb8a13f9afa7b6639af&frcectupt=true) (Only necessary if you want battery measurement included).
- Suitable rigid box. I'm currently using a (trimmed) old plastic business card box I had laying around which is working pretty well ([like this](https://rover.ebay.com/rover/0/0/0?mpre=https%3A%2F%2Fwww.ebay.co.uk%2Fulk%2Fitm%2F201470954018))
- Soldering iron, solder, wires, snips, pliers, insulating tape, heatshrink tubing, sticky dots, craft knife, tape

### Instructions

1. First get your pi setup - follow omnipy setup link.

2. Remove the SD card from the pi and put it somewhere safe. I strongly recommend making a backup image of the card.

3. With snips, remove the power socket from the LipoShim. Solder wires to the LipoShim battery inputs.   (If you'd rather not, you could get hold of a 2-pole JST connector to plug into the LipoShim, or cut one off the lipo battery you get. I didn't do this because removing the socket saves a fair bit of height, ultimately resulting in a more compact solution). Note that you need moderately thick wires, this is for power supply, perhaps up to 1A 5v peak.

4. (Optional battery measurement) The battery measurement circuitry uses a resistor bridge, and an analogue-digital converter IC. This diagram shows how the parts fit together:

<img src="https://github.com/dexdan/pivoltage/blob/master/batt_check3.PNG?raw=true" />

(If  you want to zoom in, a [powerpoint version](https://github.com/dexdan/pivoltage/blob/master/batt_check_3.pptx?raw=true) is available).

To get this setup, you need to start by applying 3cm of heatshrink tubing to the 180k resistor (failing that, covering in tape), and then soldering one end of it to the BAT+ pin in the LipoShim.

<img src="https://github.com/dexdan/pivoltage/blob/master/resistor.jpg?raw=true" width=400 />

<img src="https://github.com/dexdan/pivoltage/blob/master/liposhim_res.jpg?raw=true" width=400 />

5. Now snip down your header pins to give 6 x 2 pins. Solder these to the LipoShim with the plastic bit underneath (ie on the opposite side to the components).

6. Apply the supplied rubber stick-on foot to the bottom of the LipoShim on the corner diagonally opposite the hole.

7. Insert the header pins into the pi. These need to go right up to the end so the hole in the LipoShim lines up with the hole in the pi. You"re basically mounting the LipoShim on top of the processor and sd card holder. Solder header pins to pi. I found that the pins were actually a bit long - trim then down with snips after soldering if possible to save height.

8. (Optional battery measurement) Referring to the diagram at step 4, now prepare you MCP3002 IC. This is a bit fiddly. Referring to the diagram and photos below, you need to bend pins 1, 4, 5, 6, and 7 down and then in an L shape, so that they will fit direct into the Raspberry Pi GPIO bus - I did this with small pliers. Pins 8 and 2 should be bent outwards and pin 3 should be cut off. 

<img src="https://github.com/dexdan/pivoltage/blob/master/adc_pins_bent.jpg?raw=true" width=400 />

_Showing underside of MCP3002 with pins bent_

Then solder in the MCP3002 to the Raspberry Pi. There are 2 legs to be soldered in on one side, and 3 on the other, as per the diagram. These need to be soldered from beneath the IC. Check the joints for continuity with a meter.

9. (Optional battery measurement) Referring to the diagram at step 4, fit the 100k resistor into pin 30 of the Pi, then join it to the 180k resistor coming from the Liposhim, and join the centre of the resistor bridge to the IC pin 2. Also use a short length of wire to connect pin 17 of the Pi to IC pin 8 (VDD).

<img src="https://github.com/dexdan/pivoltage/blob/master/liposhim_res_in_rig.jpg?raw=true" width=400 />

<img src="https://github.com/dexdan/pivoltage/blob/master/adc_mounted.jpg?raw=true" width=400 />

10. Now take your RileyLink. Either remove the battery socket with snips or (probably better - given height less critical for the RileyLink) just cut the battery wires off from the battery supplied with the RileyLink) and leave the plug in with a couple of cm of wire. NOTE: LIPOS ARE DANGEROUS AND CAN CATCH FIRE. This can happen if they get shorted. So make sure that you put insulating tape on both wires of the lipo that was supplied with the RL. You won't be needing that battery any more.

11. Solder wires on to the plug to extend the power wires to the RileyLink. Cover joins with heatshrink tubing or insulating tape. (Note: the wires need to be reasonably thick as otherwise there is a risk that at peak times the power supply to the RL may be insufficient which may mean it fails to communicate).

12. Use insulating tape bottom & top to join the Pi and the RileyLink tight together, side by side. You are aiming for a layout where the antenna of the RileyLink overhangs the lipo. The more overhang, the better range you will get from your rig.

<img src="https://github.com/dexdan/pivoltage/blob/master/rig_connections2.jpg?raw=true" width=400 />

13. Solder wires to the BAT + and - connections on the [TP4056] charging module.

14. Use sticky pads to fix the boards onto the battery. (**Important:** ensure you use enough sticky pads to give some spacing between the header pins and the lipo - you need to avoid the pins poking into the lipo, as piercing the lipo could cause a fire). Work out how you are going to mount the [TP4056] charging module so there is resistance when you push the charging plug in. In events I ended up wiring this (for mechanical strength) onto a piece of bridging plastic which is butted up against the boards.

15. Solder together the negative power wires from the LipoShim, the RileyLink, the charging module and the negative power lead from the battery. Cover in insulating tape.

16. Repeat for the positive wires. 

17. Use a short piece of wire to connect pins EN to GND on the liposhim. This powers off the pi. While doing this, insert your SD card and remove the wire. Your Pi will start to boot. You should see various LEDs - the blue power LED on the LipoShim, the green activity LED on the pi which should boot up, and possibly the green radio LED on the RileyLink. (Note that the little switch on the RileyLink  needs to be turned on, ie pushed toward the USB connector).

18. Test things are working - ie that you can SSH to the pi, and that the RileyLink can control pods via AndroidAPS.

19. Drop the setup into a [business card] box. It should be quite a tight fit. 

<img src="https://github.com/dexdan/pivoltage/blob/master/rig_boxed.jpg?raw=true" width=400 />

20. With a craft knife, lightly mark out the location of the USB charging socket on the charging module onto the case. Remove all the circuitry then cut out a hole for the charging. Reinsert the setup  and make an assessment of the height. Then use a craft knife to trim the box to height. Repeat the process (hole for charging & trim for height) with the lid. Mine ended up about 20mm thick, giving a pocketable overall size of 100x65x20mm.

21. I cut some random other bits of plastic to size to fill gaps / stop things rattling around (also mounted the charging module onto one of these), then fitted them in place with sticky tabs.

22. If needed - line all or part of the inside of the lid with electrical tape - I found the LEDs were rather bright overnight.

23. If needed, make yourself a label for the back with contact details and perhaps a logo to indicate this is a medical device - eg https://goo.gl/images/rVvM4q

24. The hardware aspect is done! You charge via the micro usb charge socket into the charging module - red LED on module when charging. That charges the battery which is shared between RileyLink and pi. I've found that 4200mah battery happily lasts a day (this should do around 30 hours on a full charge).

25. Note: In this setup, if you need to turn off the pi (eg if you want to remove the sd card) type at the SSH shell:

```sudo shutdown now```

To turn the pi on again, take a short length of wire and use it to connect the EN and GND pins together on the LipoShim (effect of this is to turn off the power from LipoShim to the pi). Then remove the wire (which turns power to pi back on) and the pi will boot up.

## Software setup

26. It is necessary to install the software associated with the LipoShim - at the SSH command line enter

```curl https://raw.githubusercontent.com/dexdan/clean-shutdown/master/zerolipo_omnipy | bash```

This will install code to safely shut down the pi if the battery is running out. This is important - without it, sudden loss of power to the pi could trash the sd card. More details of the code, if needed, are at https://github.com/pimoroni/clean-shutdown/blob/master/README.md.

27. (Optional battery measurement) Install libraries necessary for battery measurement. At the SSH command line enter

```sudo apt-get install python3-rpi.gpio```

This will install the GPIO libraries necessary to use the voltage measurement. If your version of Omnipy is prior to 1.4.2 (6 May 2019) you will also need to upgrade it to include battery measurement.

28. (Optional battery measurement) In AndroidAPS, under preferences / overview / advanced settings, you can change the (rig) battery level at which you want the 'BAT' text on the home screen to turn amber or red. If you want to see the battery percentage on the watch, you need to do two things. First, in the Wear settings (on the watch), select 'show rig battery'. 

Second, the AndroidAPS-omnipy code needs amending. In Android Studio, search for WatchUpdaterService.java. Change line 734 - FROM

```String rigBattery = NSDeviceStatus.getInstance().getUploaderStatus().trim();```

TO -

```String rigBattery = Integer.toString(ConfigBuilderPlugin.getPlugin().getActivePump().getBatteryLevel()) + "%";```

Then rebuild your APK and reinstall on your phone. This then will show rig battery on your watch. (The first % in the white band is phone battery; the second percentage rig battery).

<img src="https://github.com/dexdan/pivoltage/blob/master/watch_batt.jpg?raw=true" width=400 />

The battery level is also available in Nightscout if you hover the 'pump' pill.

29. (Optional battery measurement) In AndroidAPS, if you want the battery level % to appear on the home screen next to the 'BAT' text instead/as well as the watch, then in Android Studio, search for OverviewFragment.java and change line 1423 - FROM

```applyStatuslight(batteryView, "BAT", batteryLevel, batWarn, batUrgent, -1, false);```

TO -

```applyStatuslight(batteryView, "BAT " + Integer.toString((int)batteryLevel) + "%", batteryLevel, batWarn, batUrgent, -1, false);```

And rebuild / reinstall the APK.

30. If you are finding power doesn't last a day then try disabling the hdmi on the pi - this should save 400-600mah per day. See https://www.jeffgeerling.com/blogs/jeff-geerling/raspberry-pi-zero-conserve-energy.

## CPU temperature

My experience has been that no heatsink is needed on the Raspberry Pi, given the relatively low CPU load put on the processor by Omnipy. However, if you want to check the CPU temperature to make sure, use the command ```/opt/vc/bin/vcgencmd measure_temp```. Any temperature above 80degC is too hot and will require a heatsink. (Although my experience is that temperatures are in the low 40degCs.

## Alternative rig setups

Alternatives to the Pimoroni LipoShim to power the pi from a lipo are the AdaFruit Powerboost 1000 (https://www.adafruit.com/product/2465), and the JuiceBox Zero (https://juiceboxzero.com/). The latter is not particularly recommended though as it is difficult to mount in a case, and some have reported overheating.
