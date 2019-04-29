[logo to be added, also need to re-add links to aaps, rl, slack etc. also propose to add Miguel's hardware photo]

## What is Omnipy?

The Omnipy system allows AndroidAPS to be used with the original Omnipod ('Eros' pods and not Omnipod Dash). The system [requires](Requirements) a Raspberry Pi, a RileyLink, Omnipy software running on the Pi, an Android device and a [special version](https://github.com/winemug/AndroidAPS) of AndroidAPS. 

The code is stable and in public testing. It has been used by tens of users since early 2019 with over 600 days of successful live use, with consequent improvements in diabetes control.

While significant effort is invested in developing and testing omnipy, it does and it will have bugs like all other software. It is your decision to use it as you see fit, it is also your responsibility to ensure that it's working as you intended it to. Be advised to be on the lookout for possible software fixes and upgrades by subscribing to the wiki, project github page and joining in on the slack channel.

## How easy is setup?

Setup is accessible for the technically inclined. It involves setting up a SD card for the Raspberry Pi, running a series of installation scripts, and fixing any issues as you go. As with AndroidAPS, it also involves using Android Studio to compile a special version of AndroidAPS, and loading that onto your Android device. This wiki (follow links below) gives detailed instructions. 

The Raspberry Pi Omnipy setup process is being simplified, with a SD card image available soon for download, doing away with the need to run installation scripts. This system should also simplify wifi and Bluetooth setup.

The Pi connects to the Android device via a Bluetooth (or Wifi) tether; and connects to the RileyLink via Bluetooth.

Hardware-wise, a popular setup is a USB battery pack, RaspberryPi (Zero W) and RileyLink (433Mhz) in a pouch, typically charged overnight. Some have built more compact pocket-able rigs with a Lipo battery, RaspberryPi and RileyLink in a single case. See [this page](https://github.com/winemug/omnipy/wiki/Hardware-&-power-setup) in the wiki for some examples.

There is an active community on Slack who can assist with setup and use – join the OmniCore slack space using this invitation link. You can also find out the latest on development changes.

## Do I need to use the Omnipod PDM?

No.

## Do pods fail?

The vast majority of pods last the full three days. There are however a small proportion of pod errors reported, mainly related to if you walk away from the rig mid-command. Such problems are likely to be common across all Omnipod DIY artificial pancreas setups, and have been minimised as far as possible in Omnipy. We are also open to making improvements based on feedback.

## How does Omnipy relate to other Omnipod artificial pancreas setups?

The history to Omnipy is rather separate to that of Loop (on iphone), and of separate (although increasingly linked) efforts to develop Omnipod drivers for AndroidAPS (designing out the Raspberry Pi). Omnipy was created by Barış Kurtlutepe, originally as a protocol test project using a USB radio to communicate with the OmniPod. Initially it was not linked to any artificial pancreas system, but subsequently AndroidAPS was added to create a proof of concept, together with use of RileyLink. It became so useful that the code was released in spring 2019 and the project developed further.

It is currently the only way to use an Omnipod with AndroidAPS.

## Disclaimer And Warning

**By using this software, you agree to do so at your own risk and absolve the author(s) from liability for any kind of damage resulting from the use of it.**