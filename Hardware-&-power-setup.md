To make use of the setup, as well as wearing the pod, you (or your child) will need to carry around:
- A raspberry pi zero w with an appropriate  power supply
- A RileyLink with power
- Android phone with Android APS
- (Ideal but not essential) a Wear watch

## Typical setup

A typical setup is to use a power bank (5000mah is plenty for a day) kept in some kind of case together with pi, RileyLink and perhaps the phone. Example:

[[https://github.com/winemug/omnipy/blob/master/img/IMG_20190225_153930.resized.jpg]]

Inside:

[[https://github.com/winemug/omnipy/blob/master/img/IMG_20190225_154037.resized.jpg]]

In using this setup, you need to look for a power bank which does not cut the output supply when it is being charged.
--example link--
(Sudden loss of power to the pi can trash the sd card). If you haven't got such a power bank then you need to safely shut down the pi from the command line before you charge the power bank by typing at the SSH shell:

```sudo shutdown now```

## Example pocket-able setup

A compact pocketable setup can be built as follows. Note that this needs soldering & basic electronics skills.

### Parts list
- Raspberry pi zero - widely available
- Micro SD card for pi - at least 8gb - widely available
- LipoShim - https://shop.pimoroni.com/products/lipo-shim
- Suitable header pins - often these come with the pi but if not you're looking for 2.54mm 2x20 double row - https://rover.ebay.com/rover/0/0/0?mpre=https%3A%2F%2Fwww.ebay.co.uk%2Fulk%2Fitm%2F123151514299
- RileyLink with firmware v2.2 and 433MHz antenna (note if you already have one with 916MHz you can modify - see 'increasing radio range link below - https://getrileylink.org
- Lipo - 3.7v, something of 4000mah or more, something around 50mm x 90mm, the thickness not critical - I got mine from an unwanted phone power case, but this one is similar https://rover.ebay.com/rover/0/0/0?mpre=https%3A%2F%2Fwww.ebay.co.uk%2Fulk%2Fitm%2F123459244137
- Suitable rigid box. I'm currently using a (trimmed) old plastic business card box I had laying around which is working pretty well (like this - https://rover.ebay.com/rover/0/0/0?mpre=https%3A%2F%2Fwww.ebay.co.uk%2Fulk%2Fitm%2F201470954018)
- Soldering iron, solder, wires, snips, insulating tape, sticky dots, craft knife, tape

### Instructions

1. First get your pi setup - follow omnipy setup link.

2. Remove the SD card from the pi and put it somewhere safe. I strongly recommend making a backup image of the card.

3. With snips, remove the power socket from the LipoShim. Solder wires to the LipoShim battery inputs.   (If you'd rather not, you could get hold of a 2-pole JST connector to plug into the LipoShim, or cut one off the lipo battery you get. I didn't do this because removing the socket saves a fair bit of height, ultimately resulting in a more compact solution).

4. Snip down your header pins to give 6 x 2 pins. Solder these to the LipoShim with the plastic bit underneath (ie on the opposite side to the components).

5. Apply the supplied rubber stick-on foot to the bottom of the LipoShim on the corner diagonally opposite the hole.

6. Insert the header pins into the pi. These need to go right up to the end so the hole in the LipoShim lines up with the hole in the pi. You"re basically mounting the LipoShim on top of the processor and sd card holder. Solder header pins to pi. I found that the pins were actually a bit long - trim then down with snips after soldering if possible to save height.

7. Now take your RileyLink. Either remove the battery socket with snips or (probably better - given height less critical for the RileyLink) just cut the battery wires off from the battery supplied with the RileyLink) and leave the plug in with a couple of cm of wire. NOTE: LIPOS ARE DANGEROUS AND CAN CATCH FIRE. This can happen if they get shorted. So make sure that you put insulating tape on both wires of the lipo that was supplied with the RL. You won't be needing that battery any more.

8. Solder wires on to the plug to extend the power wires to the RileyLink. Cover joins with insulating tape.

9. Use insulating tape bottom & top to join the Pi and the RileyLink tight together, side by side.

[[https://github.com/winemug/omnipy/blob/master/img/20190303_223201-1134x2016.jpg]]
_LipoShim mounted on pi, wires attached, boards taped together_

10. Use sticky pads to fix the boards onto the battery.

[[https://github.com/winemug/omnipy/blob/master/img/20190303_225254-1134x2016.jpg]]
_Boards attached to battery_

11. Solder together the negative power wire from the LipoShim, the negative power wire from the RileyLink and the negative power lead from the battery. Cover in insulating tape.

12. Insert sd card into pi.

13. Repeat step (11) for the positive wires. NOTE you need to be bold in connecting these together all at the same time - any 'on off' risks of bricking your SD card.

14. You should see various LEDs - the blue power LED on the LipoShim, the green activity LED on the pi which should boot up, and possibly the green radio LED on the RileyLink. (Note that the little switch on the RileyLink  needs to be turned on, ie pushed toward the USB connector).

[[https://github.com/winemug/omnipy/blob/master/img/20190303_225749-2016x1134.jpg]]
_System running_

15. Test things are working - ie that you can SSH to the pi, and that the RileyLink can control pods via AndroidAPS.

16. Install the software associated with the LipoShim - at the SSH command line enter

```curl https://get.pimoroni.com/zerolipo | bash```

This will install code to safely shut down the pi if the battery is running out. This is important - without it, sudden loss of power to the pi could trash the sd card. More details of the code, if needed, are at https://github.com/pimoroni/clean-shutdown/blob/master/README.md.

17. Drop the setup into a [business card] box. It should be quite a tight fit - certainly left to right - this is important as you need to be able to push against something when you insert the charging cable into the RileyLink. 

[[https://github.com/winemug/omnipy/blob/master/img/20190303_230650-2016x1134.jpg]]
_Starting to fit the box_

18. With a craft knife, lightly mark out the location of the USB charging socket (the one on the RileyLink, not the pi) onto the case. Remove all the circuitry then cut out a hole for the charging. Reinsert the setup  and make an assessment of the height. Then use a craft knife to trim the box to height. Repeat the process (hole for charging & trim for height) with the lid. Mine ended up about 20mm thick, giving a pocketable overall size of 100x65x20mm.

[[https://github.com/winemug/omnipy/blob/master/img/20190304_000617-2016x1134.jpg]]
_Finished product_

[[https://github.com/winemug/omnipy/blob/master/img/20190304_002121-1134x2016.jpg]]
_To scale next to pod_

19. I cut some random other bits of plastic to size to fill gaps / stop things rattling around, then fitted them in place with sticky tabs.

20. If needed - line all or part of the inside of the lid with electrical tape - I found the LEDs were rather bright overnight.

21. If needed, make yourself a label for the back with contact details and perhaps a logo to indicate this is a medical device - eg https://goo.gl/images/rVvM4q

22. Done! You charge via the mini usb charge socket into the RileyLink - red LED on RileyLink. That charges the battery which is shared with the pi. I've found that 4200mah battery happily lasts a day.

23. If you are finding power doesn't last a day then try disabling the hdmi on the pi - this should save 400-600mah per day. See https://www.jeffgeerling.com/blogs/jeff-geerling/raspberry-pi-zero-conserve-energy.

24. Note: In this setup, if you need to turn off the pi (eg if you want to remove the sd card) type at the SSH shell:

```sudo shutdown now```

To turn the pi on again, take a short length of wire and use it to connect the EN and GND pins together on the LipoShim (effect of this is to turn off the power from LipoShim to the pi). Then remove the wire (which turns power to pi back on) and the pi will boot up.


