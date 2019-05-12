### **omnipy v1.4.3**
May 12th, 2019

_Fixes:_
* Removed the hotspot and wi-fi connection related scripts introduced in v1.4.2 which caused several connection problems on the Raspberry Pi.
* Fixed a bug where connection recovery was not working as intended.
* Fixed an issue with activation that prevented pods from activating if it didn't succeed on the first try.
* Fixed android aps dialog windows disappearing when the user inadvertently clicks outside the window
* Fixed a bug when trying to activate a pod without an active user profile crashed AndroidAPS.

### **omnipy v1.4.2**
May 6th, 2019

_Fixes:_
* Fixed a bug introduced in v1.4.1, which may cause a fault error 49 under bad radio reception
* Changed battery level display rounding from 5% to 1% accuracy

_Known Issues_
* Pod activation (1st step) may fail under circumstances with an "unknown error" message. Don't throw the pod away, to work around this problem, click on "Update Status" after the error message until it reports success and try the 1st step again.
* Raspberry Pi is running warmer than usual due to a bug introduced in v1.4.1
* Pods are silent during (almost) all operations

### **omnipy v1.4.1**
May 5th, 2019

_New features & improvements:_
* Improvement of handling communication failures due to reception problems
* Languages Support for translation purpose (French translation done already)! Courtesy of [Yann](https://github.com/kywalh).
* A new raspberry pi service which ensures wireless connections are kept alive
* Wireless hot-spot feature for the raspberry pi! Courtesy of [Jeff](https://github.com/scudrunner), that activates and deactivates automatically
* Raspberry pi battery rig monitoring! Courtesy of [Dan](https://github.com/dexdan). See also wiki for [rig examples](https://github.com/winemug/omnipy/wiki/DIY-rig-setup). 

_Fixes:_
* A workaround which wasn't working in case of communication failures
* Fixed message "pod with lot 0 and serial 0 removed" while activating a new pod.

_Known Issues_
* Pods are silent during all operations.
* Depending on the pod version (yet unknown) you may receive hourly "pod expired" alerts after 72h, until the 80th hour.

### **omnipy v1.4**
April 29th, 2019

_New features & improvements:_
* Pod activation
* Basal rate setting (as per Profile function in AAPS)
* Headless setup for raspberry pi
* Performance improvements in AndroidAPS application
* Significant stability improvements in BLE connections and in pod communication

_Fixes:_
* Bluetooth tethering now works on newer android phones
* Auto detection of omnipy network address in AndroidAPS is now working

_Known Issues_
* Activated pods will not have reservoir based alerts and pod expiry nearing alerts.
* Depending on the pod version (yet unknown) you may receive hourly "pod expired" alerts after 72h, until the 80th hour.

### **omnipy v1.2**
March 17th, 2019

_Fixes:_
* Fixed an issue where failed pod commands were interpreted as successful by AAPS
* Fixed issue with temp directory creation which would lead to rileylink bt address not being saved
* Service now exits with error if it cannot read the password key during start-up
* Set password script is now restarting the service for changes to take effect

_New features & improvements:_
* Pump status is now uploaded to nightscout
* Version number embedded in AAPS About dialog

_Known issues:_
* SetBasalProfile is faking the action as before in v1.0 & v1.1, no actual basal profile changes are sent to the pod.
* FileNotFoundError during setup or operation with a message similar to: "No such file or directory: /run/user/1000/omnipy/". As a workaround, run this command after each restart of the raspberry pi:<br/>```mkdir -p /run/user/1000/omnipy```

_Links_
* [omnipy v1.2](https://github.com/winemug/omnipy/releases/tag/v1.2)  
* [AAPS v2.1.2 for omnipy v1.2](https://github.com/winemug/AndroidAPS/releases/tag/omnipy_v1.2_aaps_v2.1.2)  

***


### **omnipy v1.1**
March 16th, 2019

_Fixes:_
* An edge case where a bolus under 0.50U could be transmitted twice, if radio reception follows a pattern of: Barely possible for 30 seconds - complete breakdown for 60 seconds at the right moment of the message sequence, and barely working again for the next 30 seconds. Omnipy will now recognize the failed attempt and recover the pod from crashing if it becomes reachable within 4 minutes.
* Fixed bug in UDP beacon service, now AAPS will detect the ip address of omnipy automatically if configured to do so.


_New features & improvements_
* Intermittent BLE disconnections (due to reception or RL battery issues) now will be recovered automatically during message transmission to prevent total communication failures.
* Adaptive power amplification during message transmission for faster and more reliable operation when the RL and pod are too close, or are too far.
* Better Android APS stability and performance via complete rework of how AAPS communicates with the omnipy API.
* Connection and disconnection from omnipy now indicated in the UI via standard AAPS interface style.
* "Omnipod/PDM" tab now shows a brief status of connection to omnipy and some information on the active pod.
* Added an update script for future versions
* omnipy service will now perform a graceful shutdown and wait for the currently running comand to finish.
* Reduced file i/o on the SD card to improve stability

_Known issues_
* SetBasalProfile is faking the action as before in v1.0, no actual basal profile changes are sent to the pod.

_Links_
* [omnipy v1.1](https://github.com/winemug/omnipy/releases/tag/v1.1)  
* [AAPS v2.1.2 for omnipy v1.1](https://github.com/winemug/AndroidAPS/releases/tag/omnipy_v1.1_aaps_v2.1.2)  

***

### **omnipy v1.0**
March 3rd, 2019

First release

_Known issues_
* Detect IP address automatically in AAPS is not working
* Setting a basal profile from AAPS doesn't work
* The user interface on "PDM/Omnipod" tab in AAPS is a mock-up only and not functional.

Links:  
[omnipy v0.1](https://github.com/winemug/omnipy/releases/tag/v0.1) (incorrectly named v0.1)  
[AAPS v2.1.1 for omnipy v1.0](https://github.com/winemug/AndroidAPS/releases/tag/omnipy_v1.0_aaps_v2.1.1)  