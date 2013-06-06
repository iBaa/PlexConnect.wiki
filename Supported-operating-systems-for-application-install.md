### **Supported**

* OSX 10.6 through 10.8 (client versions)
* Windows XP
* Windows Vista
* Windows 7
* Windows 8
* Windows Home Server 2011 (WHS2011)

### **3rd party end user guides/packages**
* Synology NAS devices - A PlexConnect spk for Synology has been released [here]
(http://synology.mdevries.org/spkrepo/packages). NB this does not seem to resolve the SemLock issue preventing it from running, hopefully it will be fixed soon.
* ReadyNAS NAS devices - An guide on how to install can be found [here]
(http://forums.plexapp.com/index.php/topic/70190-plexconnect-on-a-nas-drive-readynas/?p=406097)
* Windows Server (2000-2012) - A guide to how to use it with IIS and the Windows DNS server providing the webserver and DNS services can be found [here](http://forums.plexapp.com/index.php/topic/70321-running-with-local-dns-server-and-iis/).

### **Unsupported**


* OSX server
* Unraid [(but see this post)](http://forums.plexapp.com/index.php/topic/57831-plex-atv-think-different/?p=401895)
* Linux (Ensure Python 2.x is installed, disable or change the ports of any web servers  and make an necessary firewall edits. NB Ubuntu users may need to disable [dnsmasq](http://www.ubuntugeek.com/how-to-disable-dnsmasq-in-ubuntu-12-04precise.html))
* Linux NAS devices (if you have Python 2.x installed, edit the firewall (if present), and ensure any management web server is not on port 80 then it will likely work)
* Virtualised operating systems

**NB just because an operating system is not officially supported it does not mean it will not work, please let us know if you have success with them.**