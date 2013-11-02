**NB you must have a working Plex Media Server (PMS) already up and running.**

### **Attention!**
Since Apple switched from http to https requests for the trailers app (27Aug), installation got a little bit more cumbersome.

In short...
- you need a recent PlexConnect version - stamped later than 27.Aug
- you need to generate a certificate for PlexConnect and aTV
- you need to install the certificate on your aTV to make it trust your PlexConnect server

As we are working to fix those hiccups, please refer to...
- [Plex Forums - When Apple updates Apple TV...] (http://forums.plexapp.com/index.php/topic/79086-when-apple-updates-apple-tv) for general information.
- [Plex Forums - Windows specific instructions...] (http://forums.plexapp.com/index.php/topic/79540-windows-specific-instructions-for-creating-and-installing-the-ssl-cert/) for an installation run down on a Windows machine.
- [AppleTV + SSL + PlexConnect] (http://langui.sh/2013/08/27/appletv-ssl-plexconnect/) for a detailed walk through the "certification process". Thanks Paul!

**And, please, don't post your certificate file anywhere. It is meant to be secure, private, whatever. Don't do it. Never. No!**

### **OSX**
[**OSX and ATV (with 5.2 firmware & ethernet internet connection) installation guide**](https://github.com/iBaa/PlexConnect/wiki/OSX-and-ATV-with-5.2-firmware-and-ethernet-internet-connection-installation-guide)

This guide can also be used with firmwares prior to 5.2 and those with ATV devices on wireless connections, just use some common sense for changing the DNS on the ATV and leave the subnet mask and router settings as they are (the screens are slightly different for this bit only). Specific guides targeting the different firmwares and wireless connections will follow.

### **Windows**
[**Windows 7 and ATV with 5.2 firmware and ethernet internet connection installation guide**](https://github.com/iBaa/PlexConnect/wiki/Windows-7-and-ATV-with-5.2-firmware-and-ethernet-internet-connection-installation-guide)

The Windows guide should be suitable to use for XP, Vista, 7 and 8.  
**NB WHS requires some extra steps:**

1. Go to IIS Manager, under 'sites' make sure there are no sites running on port 80.

2. Go to Windows Firewall and create a new 'Inbound Rule' for python.exe to allow it access to the internet. 

### **Linux (generic)**
One of our users posted a very good guide [here](http://forums.plexapp.com/index.php/topic/71220-linux-install-for-plex-connect/?hl=linux).

NB If running the client version of Ubuntu you must disable dnsmasq or configure PlexConnect to use this instead.


### **3rd party end user guides/packages**

* **OSX Server** - a great guide can be found in this [thread](http://forums.plexapp.com/index.php/topic/71085-a-guide-to-how-i-got-plexconnect-running-on-os-x-server-107/).

* **Windows Server (2000-2012)** - A guide to how to use it with IIS and the Windows DNS server providing the webserver and DNS services can be found [here](http://forums.plexapp.com/index.php/topic/70321-running-with-local-dns-server-and-iis/). Also see how to edit the new advanced settings [here](https://github.com/iBaa/PlexConnect/wiki/Settings-for-advanced-use-and-troubleshooting).

* **UnRAID** - a great guide can be found in this [thread](http://forums.plexapp.com/index.php/topic/70272-plexconnect-on-unraid/).

* **Tomato router DNS/HTTP redirects** - A guide on how to configure your Linux-based Tomato router to do both DNS and HTTP interception resulting in zero-configuration on the ATV and ability to forward requests to PlexConnnect running on any IP/port combination can be found [here](http://forums.plexapp.com/index.php/topic/70767-using-dnsmasqiptables-to-redirect-dnshttp-traffic-on-tomato/). Also see how to edit the new advanced settings [here](https://github.com/iBaa/PlexConnect/wiki/Settings-for-advanced-use-and-troubleshooting).


* **Synology NAS devices** - Use [this guide (including working SPK)](http://forums.plexapp.com/index.php/topic/72356-plexconnect-on-synology/). NB do not use the SPK on the Synology site as it is out of date and does not work for a lot of users (we will try and get it replaced with the working one).


* **ReadyNAS NAS devices** - An guide on how to install can be found [here]
(http://forums.plexapp.com/index.php/topic/70190-plexconnect-on-a-nas-drive-readynas/?p=406097)

* **QNAP NAS devices** - An guide on how to install can be found [here]
(http://forums.plexapp.com/index.php/topic/70373-plexconnect-running-on-a-qnap-nas)

* **NAS4Free** - An guide on how to install can be found [here]
(http://forums.plexapp.com/index.php/topic/80919-help-getting-plexconnect-to-work-on-nas4free/)




### **Advanced settings**
[How to edit the new advanced settings.](https://github.com/iBaa/PlexConnect/wiki/Settings-for-advanced-use-and-troubleshooting).