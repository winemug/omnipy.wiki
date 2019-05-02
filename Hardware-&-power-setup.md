To make use of the setup, as well as wearing the pod, you (or your child) will need to carry around:
- A raspberry pi zero w with an appropriate  power supply
- A 433MHz RileyLink with power [link](https://getrileylink.org/product/rileylink433/)
- Android phone with Android APS [check compatible phones here](https://docs.google.com/spreadsheets/d/1gZAsN6f0gv6tkgy9EBsYl0BQNhna0RDqA9QGycAqCQc/edit?usp=sharing)
- (Ideal but not essential) a Wear watch

## Typical setup

A typical setup is to use a power bank (5000mah is plenty for a day) kept in some kind of case together with pi, RileyLink and perhaps the phone. 

Example 1 of rig in a case:

<img src="https://github.com/winemug/omnipy/blob/master/img/IMG_20190225_153930.resized.jpg" width="400" />
<img src="https://github.com/winemug/omnipy/blob/master/img/IMG_20190225_154037.resized.jpg" width="400" />

Example 2 of rig in case supplied with Omnipod:

<img src="https://github.com/winemug/omnipy/blob/c39c4ce8a8fbb15929b87241245c33138a677dc7/img/rig_in_omnipod_case.jpg?raw=true" width="400" />

Example 3 of rig setup showing sizes (this is with Shinngo Slim power bank, but see note below):

<img src="https://github.com/winemug/omnipy/blob/c39c4ce8a8fbb15929b87241245c33138a677dc7/img/RileyRig1_Length.jpg?raw=true" width="400" />

In using this setup, ideally you need a power bank supporting '**pass through charging**'. This means it does not cut the output supply when it is being charged. (Sudden loss of power to the pi can trash the sd card). 
Here are some power banks, their price and their theoretical duration on the rig (current consumption estimated at 150mA, no phone plugged):

| Model 	| Energy in mAh 	| Price 	| Full charging time in hours 	| Theoretical rig powering  duration in hours @150mA 	| Pass-through charging 	| Number of USB ports 	| Weigth in g 	| link 	|
|:-----------:	|:-------------:	|:------------:	|:---------------------------:	|:--------------------------------------------------:	|:---------------------:	|:-------------------:	|:-----------:	|------------------------------------------------------------	|
| generic 	| 25000 	| e27 	| 10-12 @2A	| 166 	| Yes 	|  2 	| 450 	| [Amazon](https://www.amazon.fr/dp/B07D78Y4DN/ref=twister_B07D57JGLS) 	|
| Laptone 	| 5200 		| £11 	| 5 @1A 	| 34 	| Yes	|  1	| 135	| [Amazon](https://www.amazon.co.uk/dp/B01HFGQ4EC/ref=cm_sw_r_cp_apa_i_qfQICbB9VS4KF)	|
| Spigen F706C 	| 5000 	        | e11 	| unknown      	| 33	| Yes	|  2	| 109 	| [Amazon](https://www.amazon.de/Spigen-Essential-Powerbank-Integriertes-Micro-USB/dp/B07LGQCCGB)
| Shinngo slim 	| 5000 	        | $10 	| unknown      	| 33	| See below	|  2	| 119 	| [Amazon](https://www.amazon.com/dp/B07F6QXVQX/)
| Duracell      | 3350          | £16   | unknown       | 22    | Yes   |  1    |       | [Amazon](https://www.amazon.co.uk/Duracell-Powerbank-Universal-Portable-USB-Powered/dp/B07GBH4V8L/ref=sr_1_4?keywords=duracell+powerbank&qid=1555439784&s=gateway&sr=8-4)
| Duracell      | 6700          | £20   | unknown       | 44    | Yes   |  1    |       | [Amazon](https://www.amazon.co.uk/dp/B07GBVK77T/ref=cm_sw_r_cp_apa_i_UkHTCbK2179F3)
| Duracell      | 10050         | £28   | unknown       | 67    | Yes   |  2    |       | [Amazon](https://www.amazon.co.uk/dp/B07GBVK77T/ref=cm_sw_r_cp_apa_i_UkHTCbK2179F3)

(Note that despite claiming passsthru, the Ravpower 26000mAh is not helpful as there is a brief blip when you plug it in to charge that causes the pi to reboot, so not recommended. The Shinngo Slim, linked above, maintains power OK when connecting charging, but usually reboots when you remove it from the charge - so not ideal).

If you haven't got such a power bank then you need to safely shut down the pi from the command line before you charge the power bank by typing at the SSH shell:

```sudo shutdown now```

## Example pocket-able setup

A more compact pocketable setup can be built as follows. Note that this needs soldering & basic electronics skills.

### Parts list
- Raspberry pi zero - widely available
- Micro SD card for pi - at least 8gb - widely available
- LipoShim - https://shop.pimoroni.com/products/lipo-shim
- Suitable header pins - often these come with the pi but if not you're looking for 2.54mm 2x20 double row - https://rover.ebay.com/rover/0/0/0?mpre=https%3A%2F%2Fwww.ebay.co.uk%2Fulk%2Fitm%2F123151514299
- RileyLink with firmware v2.2 and 433MHz antenna (note if you already have one with 916MHz you can modify - see 'increasing radio range' link below - https://getrileylink.org
- Lipo - 3.7v, something of 4000mah or more, something around 50mm x 90mm, the thickness not critical - I got mine from an unwanted phone power case, but this one is similar https://rover.ebay.com/rover/0/0/0?mpre=https%3A%2F%2Fwww.ebay.co.uk%2Fulk%2Fitm%2F123459244137. **Important note about lipo safety:** Lipos can catch fire. You need to take particular care to ensure (a) you have the correct polarity of the lipo (there is no reliable standard for connectors or even wire colours so recommend you check with a volt meter); (b) you don't accidentally short out the lipo; and (c) that you don't pierce the lipo.
- Lipo charger module such as TP4056 module - https://www.ebay.co.uk/itm/TP4056-USB-Li-Ion-Battery-Charger-PCB-Module-5v-1A-for-3-7v-Batt/232805629465. [NOTE: A previous iteration of this design did not use the charging module, and relied on the RileyLink to charge the shared battery. In events, the charger in the RileyLink did not provide enough power to fully top up the battery overnight. Hence I modified the design to add an additional charger module].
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

8. Solder wires on to the plug to extend the power wires to the RileyLink. Cover joins with insulating tape. (Note: the wires need to be reasonably thick - probably thicker than the ones in these photos. Otherwise there is a risk that at peak times the power supply to the RL may be insufficient which may mean it fails to communicate).

9. Use insulating tape bottom & top to join the Pi and the RileyLink tight together, side by side.

[[https://github.com/winemug/omnipy/blob/master/img/20190303_223201-1134x2016.jpg]]
_LipoShim mounted on pi, wires attached, boards taped together_

10. Solder wires to the BAT + and - connections on the [TP4056] charging module. [NEW STEP]

11. Use sticky pads to fix the boards onto the battery. (**Important:** ensure you use enough sticky pads to give some spacing between the header pins and the lipo - you need to avoid the pins poking into the lipo, as piercing the lipo could cause a fire). Work out how you are going to mount the [TP4056] charging module so there is resistance when you push the charging plug in. In events I ended up wiring this (for mechanical strength) onto a piece of bridging plastic which is butted up against the boards.

[[https://github.com/winemug/omnipy/blob/master/img/20190303_225254-1134x2016.jpg]]
_Boards attached to battery - note this was the earlier iteration without the charging module_

12. Solder together the negative power wires from the LipoShim, the RileyLink, the charging module and the negative power lead from the battery. Cover in insulating tape.

13. Insert sd card into pi.

14. Repeat step (11) for the positive wires. NOTE you need to be bold in connecting these together all at the same time - any 'on off' risks of bricking your SD card.

15. You should see various LEDs - the blue power LED on the LipoShim, the green activity LED on the pi which should boot up, and possibly the green radio LED on the RileyLink. (Note that the little switch on the RileyLink  needs to be turned on, ie pushed toward the USB connector).

[[https://github.com/winemug/omnipy/blob/master/img/20190303_225749-2016x1134.jpg]]
_System running - note this is the version before I added the charging module_

16. Test things are working - ie that you can SSH to the pi, and that the RileyLink can control pods via AndroidAPS.

17. Install the software associated with the LipoShim - at the SSH command line enter

```curl https://raw.githubusercontent.com/dexdan/clean-shutdown/master/zerolipo_omnipy | bash```

This will install code to safely shut down the pi if the battery is running out. This is important - without it, sudden loss of power to the pi could trash the sd card. More details of the code, if needed, are at https://github.com/pimoroni/clean-shutdown/blob/master/README.md.

18. Drop the setup into a [business card] box. It should be quite a tight fit - certainly left to right - this is important as you need to be able to push against something when you insert the charging cable into the charging module. 

[[https://github.com/winemug/omnipy/blob/master/img/20190303_230650-2016x1134.jpg]]
_Starting to fit the box - this was the iteration pre-charging module_

19. With a craft knife, lightly mark out the location of the USB charging socket (the one on the charging module, not the RileyLink or pi) onto the case. Remove all the circuitry then cut out a hole for the charging. Reinsert the setup  and make an assessment of the height. Then use a craft knife to trim the box to height. Repeat the process (hole for charging & trim for height) with the lid. Mine ended up about 20mm thick, giving a pocketable overall size of 100x65x20mm.

[[https://github.com/winemug/omnipy/blob/master/img/20190304_000617-2016x1134.jpg]]
_Finished product - version pre charging module_

[[https://github.com/winemug/omnipy/blob/master/img/20190304_002121-1134x2016.jpg]]
_To scale next to pod_

20. I cut some random other bits of plastic to size to fill gaps / stop things rattling around (also mounted the charging module onto one of these), then fitted them in place with sticky tabs.

21. If needed - line all or part of the inside of the lid with electrical tape - I found the LEDs were rather bright overnight.

22. If needed, make yourself a label for the back with contact details and perhaps a logo to indicate this is a medical device - eg https://goo.gl/images/rVvM4q

23. Done! You charge via the micro usb charge socket into the charging module - red LED on module when charging; it should go green when charged. That charges the battery which is shared between RileyLink and pi. I've found that 4200mah battery happily lasts a day (not fully tested but think this should do around 30 hours on a full charge).

24. If you are finding power doesn't last a day then try disabling the hdmi on the pi - this should save 400-600mah per day. See https://www.jeffgeerling.com/blogs/jeff-geerling/raspberry-pi-zero-conserve-energy.

25. Note: In this setup, if you need to turn off the pi (eg if you want to remove the sd card) type at the SSH shell:

```sudo shutdown now```

To turn the pi on again, take a short length of wire and use it to connect the EN and GND pins together on the LipoShim (effect of this is to turn off the power from LipoShim to the pi). Then remove the wire (which turns power to pi back on) and the pi will boot up.

## CPU temperature

My experience has been that no heatsink is needed on the Raspberry Pi, given the relatively low CPU load put on the processor by Omnipy. However, if you want to check the CPU temperature to make sure, use the command ```/opt/vc/bin/vcgencmd measure_temp```. Any temperature above 80degC is too hot and will require a heatsink. (Although my experience is that temperatures are in the low 40degCs.

## Alternative rig setups

Alternatives to the Pimoroni LipoShim to power the pi from a lipo are the AdaFruit Powerboost 1000 (https://www.adafruit.com/product/2465), and the JuiceBox Zero (https://juiceboxzero.com/). The latter has safe shutdown code which you can install automatically from the omnipy setup script _[pending merge of dexdan-juiceboxzero-patch branch as at 6/4/19]_. 

## Antenna range

The photos above show the original 916MHz antenna. The range for this for Omnipod is very poor, so I upgraded to a 433Mhz helical antenna. This gives about a 4m range to the pod when setup in the rig. This is OK for normal use, including sleeping. Note however that it is not as good as the range of a RileyLink in its standard box (upwards of 10m) due to the lipo acting as a ground plane.
