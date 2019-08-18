# New User Setup
## Pre-Req's for installing Omnicore and AAPS

1. Install Dexcom G6 patched or xDrip+ for CGM Data import 
	a. https://github.com/dexcomapp/dexcomapp 
	b. https://jamorham.github.io/#xdrip-plus
2. Setup and Configure Nightscout
	a. http://www.nightscout.info/wiki/welcome
	b. Link xDrip+ or Dexcom patched app to send data to NightScout
3. Download and Compile AAPS for Omnicore https://github.com/winemug/AndroidAPS/tree/omnicore_dev


## To open up the correct commit these are the specific steps to open up the proper APK package

Open up Android Studio leveraging the GIT Project Control
https://imgur.com/I3PKBnu

Use https://github.com/winemug/AndroidAPS as the Git Repository
https://imgur.com/KRmbYhv


Android Studio will ask you to use build.gradle. Click YES to open it. 
https://imgur.com/BHzf4zo

Follow the AAPS Building APK guide. 
https://androidaps.readthedocs.io/en/latest/EN/Installing-AndroidAPS/Building-APK.html

After project is loaded into AndroidStudio, select the right commit for OmniCore. Click the Arrows circled in Red.
https://imgur.com/BcokOJg

Select Checkout Tag or Revision…
https://imgur.com/oMmD1fs


Copy and paste this Commit tag: 
babca6e5b64897a3e2de5d95785811759476936b
https://imgur.com/n4mDNCj


Build the APK per these instructions:
https://androidaps.readthedocs.io/en/latest/EN/Installing-AndroidAPS/Building-APK.html

	4.  Download OmniCore and install APK https://install.appcenter.ms/users/winemug/apps/omnicore/distribution_groups/alpha%20testing

	5. Configure AAPS per the guide https://androidaps.readthedocs.io/en/latest/EN/Installing-AndroidAPS/Building-APK.html
	6. https://androidaps.readthedocs.io/en/latest/EN/Getting-Started/Sample-Setup.html



