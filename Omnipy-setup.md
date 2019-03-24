# Setting up omnipy on the Raspberry Pi
## Step 1: Install Raspbian OS

Download the "Raspbian lite" operating system as a zip file from [this link](https://downloads.raspberrypi.org/raspbian_lite_latest)

Extract the image from the zip file and write to SD-Card
 
You can use [Etcher](https://www.balena.io/etcher/) (Windows, MacOS, Linux), [Rufus](https://rufus.ie/) (Windows), or the program of your choice.  [Details can be found here.](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)


Modify the contents of the SD-Card for wireless networking --- to be described ---
1)  Enable SSH by placing a file named “ssh” (without any extension) onto the boot partition of the SD card
      The boot partition of your disk should be visible when you open file explorer (windows)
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




Insert the SD-Card you have prepared into the Raspberry Pi, attach the power cable and let your raspberry pi boot the operating system.

Note: On Pi Zero, the green light will flash seemingly random during sd-card access, if your light does not come on or stays lit green; then there is something wrong with either your Raspberry Pi or with the sd-card you have prepared.

Once the pi has booted, you should be able to connect to it remotely via ssh. In order to do that, you have to first find the **ip address** of your raspberry pi. --- describe ---

  This can be done by logging into your router and looking at the DHCP table.  The Raspberry Pi should show up with the name RasberryPi.  Depending on your router, you can also set a permanent IP address for a Pi by using the MAC address that should be shown on your router.  
  Alternate version - you may be able to SSH into you pi with IP address of raspberrypi.local
    To do this, this should be the only pi on your network, and you need to have iTunes and Bonjour installed on a Windows machine. (MacOS already has iTunes and Bonjuour installed)   
You can also use [Fing](https://play.google.com/store/apps/details?id=com.overlook.android.fing), an Android application, that discovers all devices connected to the same network as the phone.

Use ssh client to connect to the raspberry pi --- describe ---
A common windows based program to SSH is [PUTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
In putty, enter the IP address for the PI (ex. 192.168.10.115) and leave port at 22.

If you have MacOS, you can just use the built in [terminal](https://support.apple.com/guide/terminal/welcome/mac) app.  

(Note it is also sensible to install an SSH app on the Android phone to enable you to check on the pi and fix any errors when out & about. I would recommend the [Termius](https://www.termius.com/) app).

If your ssh client (PUTTY, termius, terminal, etc) is successful at connecting, you will be prompted for the login ID and password for the PI.  The default user is 'pi' and the default password is 'raspberry'


Change password for user pi.
Optionally run `raspbi-config` to configure timezone, locale, sd-card allocation, etc.

## Step 2: Install omnipy

Use ssh to connect to your raspberry pi.

Type the following to clone this repository to your pi:
```
cd
sudo apt install git -y
git clone https://github.com/winemug/omnipy.git
```
And then type the following to start installation:<br/>
```bash omnipy/scripts/pi-setup.sh```

```
Welcome to omnipy installation script
This script will aid you in configuring your raspberry pi to run omnipy

Press Enter to continue...
```
After you press Enter, the script will run through a set of steps for updating your system and installing necessary components. No user input is necessary for the first 6 steps and on a raspberry pi zero this will take anything from 15 minutes to several hours depending on what needs updating on your pi, and your internet speed. 

When this is running, watch for any errors or repositories which fail to download. (If you do spot any, then stop the script with CTRL-C and start it again).

Sample output below:

```
**Step 1/10: Updating package repositories**
Get:1 http://archive.raspberrypi.org/debian stretch InRelease [25.4 kB]
Get:2 http://raspbian.raspberrypi.org/raspbian stretch InRelease [15.0 kB]
Get:3 http://archive.raspberrypi.org/debian stretch/main armhf Packages [212 kB]     
---- more text ----

**Step 2/10: Upgrading existing packages**
Reading package lists... Done
Building dependency tree   
---- followed by a lot more text ----

**Step 3/10: Updating omnipy**
No local changes to save
Already up-to-date.

**Step 4/10: Installing dependencies**
Reading package lists... Done
Building dependency tree       
Reading state information... Done
---- followed by more text ----

**Step 5/10: Configuring and installing bluepy**
Cloning into 'bluepy'...
---- more and more text ----

**Step 6/10: Enabling bluetooth management for users**
---- some more text ----
```
Next step will require you to set-up a password for the HTTP API. The password is not stored on the raspberry pi, so it's not possible to retrieve it. You can however reset the password by running the setup script again.
**Note this password down since this will be the one to set in AAPS.**

```
Step 7/10: Omnipy HTTP API Password configuration
Enter new password (min. 8 characters): 
Repeat password: 
Password has been set.
```

The next step is for testing connection to your RileyLink as well as verifying firmware version, make sure you have the RileyLink turned on (blue / green lights flash upon start-up) before answering the question with Yes. Sample output:

```
Step 8/10: RileyLink test

This step will test if your RileyLink device is connectable and has the
correct firmware version installed.

Do you want to test the Rileylink now? (y/n) y

connecting to RL..
Connected. Verifying radio settings..
{'mac_address': '88:6b:0f:44:fc:1b', 'battery_level': 82}
All looks good.
```

**Note**: The battery level always reports a fixed value (eg 82 or 79) because in practice the RileyLink does not monitor battery levels.

In the next step, we will set up a Bluetooth Personal Area Network (PAN) in order to have the raspberry pi connect to the android device. 
If your phone does not support Bluetooth Tethering, answer no here and setup a [wifi hotspot instead](https://github.com/winemug/omnipy/wiki/WiFi-Tethering).

```
Step 9/10: Setting up bluetooth personal area network

Do you want to set up a bluetooth personal area network? (y/n) 
```
After answering the question with Y, you will get a similar output to the one below:

```
Removing existing bluetooth devices
hci0 Set Powered complete, settings: powered bondable ssp br/edr le secure-conn 

Activating bluetooth pairing mode
hci0 Set Connectable complete, settings: powered connectable bondable ssp br/edr le secure-conn 
hci0 Set Discoverable complete, settings: powered connectable discoverable bondable ssp br/edr le secure-conn 
hci0 Set Bondable complete, settings: powered connectable discoverable bondable ssp br/edr le secure-conn 
bt-agent: no process found
Agent registered
Default agent requested
Bluetooth device is now discoverable

Open bluetooth settings on your phone to search for and pair with this device
If you have already paired it on your phone, please unpair it first, then pair again

Waiting for connection..........
```

Now go to your android device, open **Bluetooth Settings** and make sure Bluetooth is **turned on**. In this document I will refer to my Samsung Galaxy S7 running Lineage OS. How the screens look, text reads is different across most Android devices but the concept is the same.

![Enable Bluetooth](https://raw.githubusercontent.com/winemug/omnipy/master/img/bt1.png)

Choose "Pair new device" and wait for the Raspberry Pi to appear in the list. If you have not configured a custom host name for your raspberry, then it will be called "**raspberrypi**":

![Pair new device](https://raw.githubusercontent.com/winemug/omnipy/master/img/bt2.png)

Click on the name of your raspberry pi and the pairing should complete within a couple of seconds. Once that's done, the setup script will display the relevant information such as:

```
Paired with Samsung Galaxy S7 (34:8A:7B:9C:F7:23).

Please enable bluetooth tethering on your phone if it's not already enabled
Waiting for connection.
```
Now you should open on your android device **Connection Settings** or **Network Settings**

![Connection Settings](https://raw.githubusercontent.com/winemug/omnipy/master/img/bt3.png)

then click on **Mobile Hotspot** or **Tethering** in the settings and enable **Bluetooth Tethering**, e.g:

![Bluetooth Tethering](https://raw.githubusercontent.com/winemug/omnipy/master/img/bt4.png)

After you have enabled bluetooth tethering on your phone, the raspberry pi will connect to your phone via bluetooth and setup will confirm this with an output similar to below:

```
**Connection test succeeeded. IP address: 192.168.44.162**
```

And the last step will set up the omnipy service, without requiring user interaction.

```
**Step 10/10: Creating and starting omnipy services**
Created symlink /etc/systemd/system/multi-user.target.wants/omnipy.service → /etc/systemd/system/omnipy.service.
Created symlink /etc/systemd/system/multi-user.target.wants/omnipy-beacon.service → /etc/systemd/system/omnipy-beacon.service.

**Setup completed.**
```

Omnipy is now installed and the service is running. Upon restart everything should start automatically including the bluetooth network connection, although some phones may turn off the tethering if the pi goes out of bluetooth range - turn it back on if need be. 

As a final step though, you should **restart** your raspberry pi to finish installation of some of the packages that were upgraded. Type in the following to restart your raspberry pi:

```sudo reboot```


Optional: once the complete configuration done, it can be useful to clone the SD card as a backup in case of hardware failure (sd card, rpi 0 w...) - follow the instructions at 
https://eltechs.com/raspberry-pi-backup/

Optional (2): Some have reported that their phone (eg SamsungS7) does not maintain the bluetooth tether on restart. The _BT AutoTether_ app (from Play store) may help with this - tick the Raspberry pi to maintain ongoing tether).

### Post set up

#### Updating your repository on the Raspberry pi:
We recommend to backup the current setup before upgrading to another one by following these steps, once logged in SSH into your pi:

HowTo backup with today's date (replace the YYYYMMDD by your date)
```
cd ~
tar -cvzf omnipy_backup_YYYYMMDD.tar.gz omnipy
```
and HowTo restore the backup:

```
cd ~
mv omnipy omnypy_revert
tar -xvzf omnipi_backup_YYYYMMDD.tar.gz
sudo reboot
```

Once the backup done, you can proceed to the omnipy git update (pull):
```
cd omnipy
git pull -f
```
Note that if you want to use a different branch, eg dev, then you would need this to be:
```
cd omnipy
git checkout dev
git pull -f
```

#### Checking your RL:
Once you have finished the original set up, you can still check the RL connection through the command line
```
python3 ~/omnipy/verify_rl.py

```

#### Downloading logs from Raspberry pi:
If you need to download / email logs from the pi, then I suggest you use [WinSCP](https://winscp.net/eng/index.php) on Windows, [Filezilla](https://filezilla-project.org/) on a mac, or Andftp on Android (from Play store). Leave your pi running, and use WinSCP/Filezilla/Andftp to connect to the pi. This will bring up a file browser window on your Windows/mac machine or phone from which you can copy / drag files from the pi. 

If you need to send one of the developers a log, the main log is ~/omnipy/data/omnipy.log.
