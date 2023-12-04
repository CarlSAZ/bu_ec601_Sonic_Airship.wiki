Use the [rapsberry pi imager](https://www.raspberrypi.com/software/) to install the following OS option:
- Raspberry PI OS (Legacy) Lite - Buster
- This project uses the 2021-05-28 version 

Archive link:

https://downloads.raspberrypi.com/raspios_lite_armhf/images/raspios_lite_armhf-2021-05-28/
[2021-05-07-raspios-buster-armhf-lite.zip](https://downloads.raspberrypi.com/raspios_lite_armhf/images/raspios_lite_armhf-2021-05-28/2021-05-07-raspios-buster-armhf-lite.zip)

Set the following advanced options:

- hostname = airship (or other name)
- username and password:
-- default to blimp, Sonic&Tails
- Configure wireless LAN
-- set this to the local wifi
- Enable SSH and use password authentication

Next, open up the SD card via file browser. If there is not an empty file named "ssh", create it. For example "touch ssh" while in the directory. 
Next edit the file cmdline.txt to add the following text at the end. This will set the MAC address for the wifi connection to be a constant (which allows the router to assign a static IP address).

g_ether.host_addr=XX:XX:XX:XX:XX:XX

First time that you boot up the raspberry pi, you will have to determine the ip address either via connecting a hdmi and keyboard or through the router.
