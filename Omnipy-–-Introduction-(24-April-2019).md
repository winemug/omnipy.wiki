[logo to be added, also need to re-add links to aaps, rl, slack etc. also propose to add Miguel's hardware photo]

## What is Omnipy?

The Omnipy system allows AndroidAPS to be used with Omnipod (Eros pods, not Dash pods). The system requires a Raspberry Pi, a RileyLink, Omnipy software running on the Pi, an Android device and a special version of AndroidAPS. 
The current master release also requires you to use the Omnipod PDM to start the pod (and set basal rate), although more recent alpha / dev releases do not need the PDM.

The code is stable and in public testing. It has been used by tens of users since early 2019 with over 600 days of successful live use, with consequent improvements in diabetes control. There may however be issues that need fixing, and we welcome more users to test the system.

## How easy is setup?

Setup is accessible for the technically inclined. It involves setting up a SD card for the Raspberry Pi, running a series of installation scripts, and fixing any issues as you go. As with AndroidAPS, it also involves using Android Studio to compile a special version of AndroidAPS, and loading that onto your Android device. This wiki (follow links below) gives detailed instructions. 

The Raspberry Pi Omnipy setup process is being simplified, with a SD card image available soon for download, doing away with the need to run installation scripts. This system should also simplify wifi and Bluetooth setup.

The Pi connects to the Android device via a Bluetooth (or Wifi) tether; and connects to the RileyLink via Bluetooth.

Hardware-wise, a popular setup is a USB battery pack, RaspberryPi (Zero W) and RileyLink (433Mhz) in a pouch, typically charged overnight. Some have built more compact pocket-able rigs with a Lipo battery, RaspberryPi and RileyLink in a single case. Instructions are in the wiki.

There is an active community on Slack who can assist with setup and use – join the OmniCore slack space using this invitation link. That Slack space also has the latest on development changes.

## Do I need to use the Omnipod PDM?

With the current master release (v1.2, 17 March 2019), pods need to be started with the Omnipod PDM (and the static basal rate set), before using the command line (typically accessed via a SSH app on your Android device) to ‘pass over’ control of the pod to Omnipy/AndroidAPS, at which point you put the PDM away. The PDM is then not used till setup of the next pod in three days time.

Dev releases from 12 April 2019 allow pods to be activated without use of the PDM, and for the basal rates to be changed as needed from AndroidAPS. Pod activation requires the command line although a user interface in AndroidAPS is in development.

## Do pods fail?

The vast majority of pods last the full three days. There are however a small proportion of pod errors reported, mainly related to if you walk away from the rig mid-command. Such problems are likely to be common across all Omnipod DIY artificial pancreas setups, and have been minimised as far as possible in Omnipy. We are also open to making improvements based on feedback.

## How does Omnipy relate to other Omnipod artificial pancreas setups?

The history to Omnipy is rather separate to that of Loop (on iphone), and of separate (although increasingly linked) efforts to develop Omnipod drivers for AndroidAPS (designing out the Raspberry Pi). Omnipy was created by Barış Kurtlutepe, originally as a protocol test project using a USB radio to communicate with the OmniPod. Initially it was not linked to any artificial pancreas system, but subsequently AndroidAPS was added to create a proof of concept, together with use of RileyLink. It became so useful that the code was released in spring 2019 and the project developed further.

It is currently the only way to use an Omnipod with AndroidAPS.

Barış’ next project is OmniCore, a user-friendly artificial pancreas system, with ironically as few components and dependencies as possible.

## Disclaimer And Warning

All information, thought, and code described here is intended for informational and educational purposes only. Use this code at your own risk, and do not use the information or code to make medical decisions.

In particular, note that this is software in development and testing. Review the wiki and release notes carefully before use.