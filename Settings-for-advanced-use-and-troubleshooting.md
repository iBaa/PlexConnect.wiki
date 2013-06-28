### Overview

PlexConnect is designed to now work out of the box on most configurations; it will use GDM to auto discover the IP of your Plex Media Server (PMS) and it will use Google's DNS server (8.8.8.8) to resolve any non-PlexConnect URL's for the aTV.
The install guides have been updated to reflect this but there are circumstances where either users want to have more control or need to manually configure settings to prevent issues.
This is done through editing a file named settings.cfg, which is created the first time that you run and then cleanly shutdown PlexConnect (press enter when the terminal or CMD window is focused and wait for the processes to be stopped and the command prompt to return).

* Do not edit settings.cfg unless you either understand what you are doing or have been instructed to do so (although you can always trash it and a new default one will be automatically generated).

* **Do not edit the settings.py file**, with the introduction of settings.cfg this file should not be edited by users any more.


### Manual configuration of the Plex Media Server (PMS) IP and port

You can change the following lines in the settings.cfg file to reflect the private IP and port of your PMS:

port_pms = 32400

ip_pms = 192.168.0.69

If GDM then fails or if you have disabled it, see below, it will then still be able to find your PMS.


### Disabling GDM auto discovery protocol

GDM is used to auto discover your PMS server, if you are having issues with it showing the wrong IP **and you know what you are doing** then you can disable this by editing the following line to show 'False':

enable_plexgdm = True

You must then manually set your IP (and port if using a non-standard one).
We are aware of an issue where GDM may get confused if you are running VmWare; the symptoms are that you cannot see your content thumbnails **and** content will not play, disabling GDM and setting a manual IP has been shown to resolve this particular issue.


### Using you ISP's or Gateway's DNS server on the ATV instead of Google's

PlexConnect is setup by default to use Google's public DNS server, however you may wish to change this to that of your gateway or ISP DNS server by editing the following line:

ip_dnsmaster = 8.8.8.8

Google's server works fine for PlexConnect but if you use the other inbuilt ATV applications you may wish to change it so that the content delivery networks serving up e.g. Netflix can tell your geographic location and serve the content from their nearest location.


### Disabling the PlexConnect DNS server to use your own

We now have an option for you to disable the PlexConnect DNS server to use your own, e.g. if you are running a server operating system. Please edit the following line to show 'False' and setup the necessary routing for trailers.apple.com in your DNS server:

enable_dnsserver = True


### Disabling the PlexConnect web server to use your own

We now have an option for you to disable the PlexConnect web server to use your own, e.g. Apache or IIS. Please edit the following lines and then configure your web server accordingly (check the forum for the stickies on [OSX server](http://forums.plexapp.com/index.php/topic/71085-a-guide-to-how-i-got-plexconnect-running-on-os-x-server-107/) and [Windows server](http://forums.plexapp.com/index.php/topic/70321-running-with-local-dns-server-and-iis/)):

port_webserver = 80

ip_webserver = 0.0.0.0

