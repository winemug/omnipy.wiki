# Omnicore DIY hardware solutions
## Introduction

Omnicore does not need special hardware beyond RileyLink. But if you are interested in having less to carry, read on for more custom solutions...

## RileyLink in Samsung S7 power case

(Still needs photos adding).

Here is how to put RileyLink (433) in a Samsung S7 battery case. It allows for use of aaps+omnicore with no hardware beyond the phone in its case. PLEASE NOTE this needs electronics / soldering skills so read thru and check you are confident to attempt it before starting.

1. I used this case - https://rover.ebay.com/rover/0/e11011.m43.l3160/7?euid=5016bbf3eb8c4d04bd4ee64c3eef40f4&bu=43165446585&loc=https%3A%2F%2Fwww.ebay.co.uk%2Fulk%2Fi%2F332929203308&sojTags=bu=bu

2. Open case - remove faux velvet sticker, undo all screws (?6), remove metal plate, undo plastic clips and it separates into two.

3. Desolder the battery. Snip away & desolder the large USB power socket.

4. Prepare RileyLink - snip away and desolder white JST battery connector, solder on wires in its place. 

4 b. Desolder antenna, replace it with 18cm piece of solid core wire (see below re tweaking the length). 

4 c. Remove black socket covers on programming pins. 

4 d. I also used a silicone conformal coating to waterproof the RL - I was trying to get a silicone spray one but couldn't get it so used this one instead which you apply like nail varnish to both sides - https://rover.ebay.com/rover/0/0/0?mpre=https%3A%2F%2Fwww.ebay.co.uk%2Fulk%2Fitm%2F171365019664 . I made sure to mask the switch & usb connector so not to gum them up.

4 e. I put electrical tape on the back of the RL board to insulate it from the case charging circuit.

5. Prepare case - get a small smd switch (like this:  https://rover.ebay.com/rover/0/0/0?mpre=https%3A%2F%2Fwww.ebay.co.uk%2Fulk%2Fitm%2F163792239569 ) and solder wires to it (middle/end poles). super glue it down to case where the usb opening is. make sure it is recessed sufficiently so the throw doesn't protrude/get caught but is also accessible with a pen. tape down wires to stop movement. 

5 b. Create a protection around switch with sellotape, and make a 'back' to allow gluing of the usb aperture so it doesn't fill too much. Use epoxy to fill this - aim to create a solid window where usb aperture is, without gumming up the switch. Allow 24hrs to set.

5 c. Place RL into case - RL USB power socket down and facing bottom of case. Use a dremmel with a small routing bit to cut away some case to allow this to fit. I needed to cut a little trough to allow space for RL USB. Make sure switch on RL board turned on.

5 d. Run wire antenna up the left side of case (side furthest form usb aperture), gently bent round top. I needed to use a dremmel to cut away some of the notches to allow it to fit. Tape down the antenna.

5 e. Solder one side of switch to +ve RL power. Cover with heat shrink tube or electrical tape.

6. Get a replacement battery. You need a smaller battery (around 4200mah but the physical dimensions are the most important) to put in place of the 6500mah battery removed from the case. Smaller size important so (i) RL will fit in case top-to-bottom and (ii) there is clearance for areal left to right. The 6500mah removed is dimensions 846088 (ie 8.4mm thick, 60mm left-right, 88mm top-bottom). You're looking for something like 845080 or slightly smaller. I found this difficult to source but found a perfect battery size using the battery out of this iphone battery case, which is 4200mah - https://rover.ebay.com/rover/0/0/0?mpre=https%3A%2F%2Fwww.ebay.co.uk%2Fulk%2Fitm%2F293048352985 (that case comes apart in similar way to S7 case... just get the battery out and chuck the rest!).

6 b. Secure battery down with double sided tape on the right hand side nearest the top (ie on usb aperture side).

7. Check for fit with everything. Case charger circuit goes on top of RL. You may need to dremmel more case away to get RL to seat far down enough.

8. Solder power -ve side all together: battery, RL,  case. Ensure switch is off then solder +ve battery, switch and case.

9. Test and adjust antenna. Turn switch on. Lightly place the metal case on top. Get Omnicore going, and use it to establish link with pod. Use 'update' status button to check db loss (between RL and pod, not phone and RL) in conversations tab. Trim antenna down by 1mm and repeat 'update' button. Keep trimming till db worsens (ie gets a bigger -ve). eg If it was -55 then gets to -53 it has got better so trim another 1mm but if results on -56 it has got worse so stop trimming.

10. Shut case. Clip together, replace metal plate, replace screws, replace faux velvet. I managed to damage the clips at the bottom which meant I needed to superglue shut to stop it gaping but shouldn't be necessary if you were careful!

11. The end result... is being able to just carry your normal phone (albeit with a power case, albeit I always had one anyway), and nothing else to manage your diabetes except a pack of sweets... this is a big deal for me! It all works surprisingly well with omnipod and aaps+omnicore. You can see the RL green LED through the epoxy which is a useful reaasurance. When you need to charge your phone press the button on the case - this should give 1-2 charges (but don't exhaust the case battery entirely or the RL won't get power).

In summary this is RL in a phone battery case, sharing the battery with phone backup battery; a wire antenna - up the side of the case (with about 12mm clearance from side of battery) and around the top; an accessible switch for RL.

## RileyLink attached to back of phone using 3d printed case

(details to be added)

**Waterproof swim-compliant RileyLink with wireless charging (in three steps, by @Edward)**

# Use at own risk, this is a work in progress, I am changing the aerial constantly. Contact @Edward on Slack for the latest design. I will update this once I have fixed the aerial design #

Some things to keep in mind... 3D parts are not waterproof. You can think of them as a sieve and under water the pressure is very high even at relatively low depths. This is sufficient to force water into most 3D designs. First off, you can paint the surface with acetone (nail varnish remover) and this will melt it just a tiny bit but enough to seal the plastic. 

## 1) MAKE A BETTER AERIAL
It is also important to remember that radio waves and water do not play nicely (this is why submarines use sonar not radar). Google "signal attenuation". Basically the higher the frequency, the worse it gets. 

Bluetooth uses 2.4GHz which for most CGM/phone combos gives a maximum range of about 5cm in fresh water and about 1cm in salt water. I use the Unihertz Atom (https://www.unihertz.com/atom) because it is waterproof and has an arm strap so you can strap the phone directly on top of the CGM (so long as you wear it on your arm). I tested this with a G6 and a Miaomiao/Libre with no problems in either a fresh water lake in Finland or the Atlantic ocean.

The omnipod uses 433MHz so the range "should" be 5.5x better than Bluetooth at the same number of decibels. Unfortunately the RL antenna is not very good and struggles to keep contact even in air sometimes. Radio theory tells us a few things to help: thicker aerial wires have less resistance which means more broadcast power; longer aerials work better than shorter ones.

The length of the aerial is very important (think tuning an analogue radio into a radio station, small movements of the dial - which change the aerial length - cause the station to quickly degrade into static). The aerial is normally either 1 wavelength, 1/2 wavelength or 1/4 wavelength.

Unfortunately the speed of light (radio is a kind of light) is also really important. It slows down by something called the "refractive index". A vacuum has a refractive index of 1.0000000; air at 1 ATM,20 C is 1.000277
The "optimum" aerial length in metres is (Speed of light in m/s)/(Frequency in Hz or "waves per second") so "metres/s" / "waves/s" = "metres * waves". To get the length, we make waves = 1, 0.5, 0.25 depending on the fraction of a wavelength we want (sorry but this is needed when we talk about signal strength in air and water)...

So "in a vacuum" we get:
Speed of light is 299'792'458 m/s, pod is 433 MHz which is 433'000'000 waves/s (does anyone know the real pod frequency?): 299'792'458/433'000'000 = 0.692361335 metre.waves which gives 69.24cm; 34.62cm; 17.31cm

In "air" we get:
Speed of light is 299'709'438 m/s which makes the aerial 0.692169603 metre.waves or 69.22cm; 34.61cm; 17.30cm

Who cares?

**In "water" at 20 C the refractive index is 1.330 and this matters because:**
**Speed of light is 225'407'863 m/s which makes   our aerial becomes 0.520572432 meter.waves or 52.06cm; 26.03cm; 13.01cm**

So to make a swim aerial we actually need either to do variable tuning (a much bigger project) or to make two RLs. **One for everyday with a 17.3 or 34.6cm aerial and one for swimming with a 13 or 26cm aerial**. This swimming RL needs to be "properly waterproof" the air one just needs to be water resistant. At the moment changing RLs with omnicore is a bit "tricky" so I am testing with omnipy as it does not need to stay paired to the RL. Unfortunately it has no good signal strength measurement readout (many other things matter which is why in the whip aerial discussion above you were advised to tune with wire clippers).

The shorter the aerial, the more small errors matter. For this project I will make a half wavelength aerial
You will need the following things: 1) Some 1.5mm2 single core mains electrical wire; 2) a 5x90 screw; 3) some string; 4) a ruler; 5) wire cutters; 6) a potato peeler: 7) some tape; 8) some epoxy resin; 9) a Qi-mobile phone wireless charger; 10) some acetone; 11) a 3D printed case (see below)

Measuring wire accurately is almost impossible because it is very hard to keep straight. Take some string and measure that to 34.6 cm in length (for air) and 26cm in length (for water). Tape it every few cm to the wire. Add 5 mm to the end (you will have lost this much in tension errors) and cut.
![Bought at https://www.obi.ch/](http://oakeley.com/wiki/string.JPG)

Next you need to remove the plastic insulation. The easiest method I found was to use a standard home potato peeler and cut the plastic insulation off by just slicing parallel to the wire away from your body like peeling potatoes (the plastic does not burn or melt because mains wire is fire resistant and it is too long to pull off easily).
![strip away plastic](http://oakeley.com/wiki/wirestrip.JPG)
![](http://oakeley.com/wiki/wirestrip2.JPG)

![](http://oakeley.com/wiki/screws.JPG)
Measure 3cm from the end of the wire and put a mark with a pen, wrap the rest of the wire tightly around the thread of a 5x90 screw. Make sure that you start at the pointy end of the screw because 2/3 of the way through, you need to unscrew it a bit to give yourself more thread to wrap round.
![](http://oakeley.com/wiki/wrap1.JPG)
![](http://oakeley.com/wiki/bend1.JPG)

Next bend the straight bit of the wire as shown in the picture below:
![](http://oakeley.com/wiki/bend2.JPG)

Remove the aerial from the RL either by melting the solder (best) or using nail clippers (if it is stuck and really won't budge).
![](http://oakeley.com/wiki/noaerial.JPG)

Then solder the new aerial onto the same spot (put a small bit of flux on the copper wire to ensure it sticks before you apply the solder)
![](http://oakeley.com/wiki/aerial.JPG)

Does it work? Yes!
![](http://oakeley.com/wiki/pair.JPG)

## 2) ADD A WIRELESS CHARGING LOOP
If you look on the underside of the RL, you will see two holes (labelled "Alt.PWR" on the top side of the RL). These can be used for direct charging of the RL battery. Note carefully the + and -.
![](http://oakeley.com/wiki/wirelessRL.JPG)
The charging loop has a top and a bottom. The plug will wrap up to the side that should be away from the charger. Note the + and -. These refer to the two outer most wires on a microUSB charger (the cheapest). Cut off the plug and carefully solder the + on the charger to the + on the underside of the RL. Solder the - to the -. It may be easier to use a bridging wire.
![](http://oakeley.com/wiki/wirelessSheet.JPG)
If all goes well you will have something like this. If you place it on a Qi charger the red LED should come on. You may have to move it about to find the best position
![](http://oakeley.com/wiki/charge.JPG)

## 3) MAKE A BOX AND WATERPROOF EVERYTHING
I am not very good at 3D CAD design. I installed Fusion-360 on a Windows VM and made a rectangular box with a lid at the narrow end. It is best to use not more than a 1mm thickness of white plastic and seal it with a big strong lid
The STL file can be downloaded from here: /http://oakeley.com/wiki/RL_big_aerial_Swim.stl
![](http://oakeley.com/wiki/box0.JPG)

This is what it looks like for real:
![](http://oakeley.com/wiki/box1.JPG)
![](http://oakeley.com/wiki/box2.JPG)
![](http://oakeley.com/wiki/box3.JPG)
It was printed in "Standard PETG (FDM)", Colour: White, 20% infill, 100μm

To waterproof "properly" paint all the electronics with epoxy. For a "good enough effort", paint the entire box inside and out with acetone (nail varnish remover). When it is dry put the electronics inside and epoxy the lid shut.