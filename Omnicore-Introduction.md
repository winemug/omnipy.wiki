# Introduction
## What is Omnicore?

Omnicore allows AndroidAPS to be used with the original Omnipod ('Eros' pods and not currently Omnipod Dash). The Omnicore app runs on an Android device, alongside a [special version](https://github.com/winemug/AndroidAPS) of AndroidAPS. The only hardware required is a RileyLink. (No Raspberry Pi is needed... Omnicore is not to be confused with [Omnipy](https://github.com/winemug/omnipy/wiki) which came first).

Currently (since 6 July 2019) Omnicore is in alpha testing. Please note that it contains various bugs (including issues with reliably recording tempoary basal rate in aaps; plus connectivity issues) and as such is not currently recommended for uninformed users. Please join the [slack channel](https://join.slack.com/t/omnicore-pdm/shared_invite/enQtNTk2MzYxOTAwNDUyLWNkZTBlYjk0ZWU1YTA1ZjA4OGVlOWQ3YWZkNmNkNzk0YjdhMWM0NmQ3ZTRiM) (omnicore channel) for updates. It is your decision to test it as you see fit, it is also your responsibility to ensure that it's working as you intended it to. 

## Will it work with my phone?

Check the [phones compatibility list](https://docs.google.com/spreadsheets/d/1kQjleNXQr5TZb8dm9M87u33fBISIz4IJ8e55x9k-Rgs/edit?usp=drivesdk).

## How should I set it up?

The procedure is as follows:

1. Get latest Omnicore apk from [appcentre](https://install.appcenter.ms/users/winemug/apps/omnicore/distribution_groups/alpha%20testing) (currently 6 July 2019 version). Install on your phone. This will work with android versions 7+ (?????).

2. Battery whitelist omnicore (nb needs doing in multiple places):

a) On Samsung S7 settings: device maintenance / battery / unmonitored apps (add omnicore to list) _AND_ device maintenance / battery usage (small button toward top) / 3 dots at top r / optimise battery usage / all apps / turn off omnicore so not optimised. 

b) On Samsung S9, need to search for battery monitoring and also search for 'Optimizing Battery Usage' ???? 

c) On Unihertz Atom whitelist in Duraspeed AND set them to not optimized in system/apps/battery.

d) Others????

3. Setup AndroidAPS (similar procedure as for normal AndroidAPS - follow the steps at https://androidaps.readthedocs.io/en/latest/EN/Installing-AndroidAPS/Building-APK.html but use the specific repo below). 

a) Use https://github.com/winemug/AndroidAPS with omnicore_dev branch, and this commit: b7e62807e34db19ceed35e52bfd73ed36eb71d61. To do this in Android Studio, go to the git link at the bottom, select "Checkout Tag or Revision" then paste the commit hash b7e62807e34db19ceed35e52bfd73ed36eb71d61 

Later ones are not currently working.

b) To fix the AAPS not showing Temp Basals correctly with Omnicore:  Edit the file:  app/src/main/java/info/nightscout/androidaps/plugins/pump/omnipod/OmnipodPdm.java in AndroidAPS (omnicore_dev branch) at lines 473, 484, 502, 521 (or somewhere close to it depending on the version of AAPS you're compiling) you'll see the line " .source(Source.PUMP);" Change that to ".source(Source.USER);"  (there should be 4 changes). Then build your APK & install on phone. Temp Basals should now reflect properly in the Home tab of AAPS and in the loop calculations.

## Disclaimer And Warning

**By using this software, you agree to do so at your own risk and absolve the author(s) from liability for any kind of damage resulting from the use of it.**