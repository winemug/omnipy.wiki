(draft with respect to omnipy v1.4)

# Setting up omnipy on the Raspberry Pi
## Install omnipy image

1) Download the image file from the [latest release](https://github.com/winemug/omnipy/releases/latest). The file is usually named "omnipy.a.b.c.zip" where a, b and c denote version numbers.

2) Write the image to an SD Card using software such as:
* [Etcher](https://www.balena.io/etcher/) (Windows, MacOS, Linux)
* [Rufus](https://rufus.ie/) (Windows)
* or [anything](https://www.google.com/search?q=write+image+to+sd+card) you feel comfortable with.

3) Insert the SD-Card into the Raspberry Pi, attach the power cable and let your raspberry pi run. Omnipy will install itself automatically and be ready to use in about 4 minutes.

Note: On Pi Zero, the green light will flash seemingly random during sd-card access, if your light does not come on or stays lit green; then there is something wrong with either your Raspberry Pi or with the sd-card you have prepared.

## Pair with your Android

1) Open **Bluetooth Settings** and make sure Bluetooth is **turned on**. 
2) Go to Bluetooth devices or bluetooth settings, choose "Pair new device" and wait for "omnipy" appear in the list. Note: If you have paired with this raspberry pi device previously, **unpair it** first. Then scan for devices and pair it again.
3) Click on "omnipy" to pair the raspberry pi via bluetooth. The pairing will happen automatically without any interaction.
4) After pairing is done, find the "Bluetooth tethering" or "Mobile hotspot / via bluetooth" option on your android phone and turn it on. After you turn on bluetooth tethering, omnipy will connect automatically to your phone within one minute.

## Install Android APS Omnipy version

The simplest way to install AAPS is to download the prebuilt version for omnipy from the releases page.

1) Download the apk file from the [latest release](https://github.com/winemug/omnipy/releases/latest). The file is usually named "omnipy.a.b.c-AAPS.x.y.z.apk" where a, b and c denote version of omnipy and x,y and z refer to the version of Android APS.

2) Copy the file to your android and install the apk.

3) Run the Android APS application and in pump selection, choose "Omnipy"

# Optional steps
## Back up the sd card
Once the complete configuration done, it can be useful to clone the SD card as a backup in case of hardware failure (sd card, rpi 0 w...) - follow the instructions at 
https://eltechs.com/raspberry-pi-backup/

## Turn BT tethering on automatically after restart
Some have reported that their phone (eg SamsungS7) does not maintain the bluetooth tether on restart. The _BT AutoTether_ app (from Play store) may help with this - tick the Raspberry pi bluetooth device to maintain ongoing tether)

### Post set up

#### Checking your RL:
Once you have finished the original set up, you can still check the RL connection through the command line
```
python3 ~/omnipy/verify_rl.py
```

#### Downloading logs from Raspberry pi:
If you need to download / email logs from the pi, then I suggest you use [WinSCP](https://winscp.net/eng/index.php) on Windows, [Filezilla](https://filezilla-project.org/) on a mac, or Andftp on Android (from Play store). Leave your pi running, and use WinSCP/Filezilla/Andftp to connect to the pi. This will bring up a file browser window on your Windows/mac machine or phone from which you can copy / drag files from the pi. 

If you need to send one of the developers a log, relevant files are in the ~/omnipy/data directory - there are a number of files which are need in that folder.

## WiFi configuration

Modify the contents of the SD-Card for wireless networking --- to be described ---
2)  create the wpa_supplicant.conf file in the boot partition.
      You can create this in a text editor and then copy it to the boot partition  

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US //«your_ISO-3166-1_two-letter_country_code»

network={
    ssid="«your_SSID»"
    psk="«your_PSK_password»"
    key_mgmt=WPA-PSK
}
```


  This can be done by logging into your router and looking at the DHCP table.  The Raspberry Pi should show up with the name RasberryPi.  Depending on your router, you can also set a permanent IP address for a Pi by using the MAC address that should be shown on your router.  
  Alternate version - you may be able to SSH into you pi with IP address of raspberrypi.local
    To do this, this should be the only pi on your network, and you need to have iTunes and Bonjour installed on a Windows machine. (MacOS already has iTunes and Bonjuour installed)   
You can also use [Fing](https://play.google.com/store/apps/details?id=com.overlook.android.fing), an Android application, that discovers all devices connected to the same network as the phone.

Use ssh client to connect to the raspberry pi --- describe ---
A common windows based program to SSH is [PUTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
In putty, enter the IP address for the PI (ex. 192.168.10.115) and leave port at 22.

If you have MacOS, you can just use the built in [terminal](https://support.apple.com/guide/terminal/welcome/mac) app.  

(Note it is also sensible to install an SSH app on the Android phone to enable you to check on the pi and fix any errors when out & about. I would recommend the [Termius](https://www.termius.com/) app).

If your ssh client (PUTTY, termius, terminal, etc) is successful at connecting, you will be prompted for the login ID and password for the PI.  The default user is 'pi' and the default password is 'omnipy'
