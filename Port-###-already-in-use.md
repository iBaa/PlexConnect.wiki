PlexConnect launches two services by default:
1. DNS - intercepts DNS requests from ATV, routes `trailers` requests to the WebServer and the rest to a real DNS (`ip_pms=` parameter in `Settings.cfg`). This service requires port 53 (by default)
2. WebServer - receives `trailers` requests from ATV and processes them. This service requires ports 80 and 443 (by default)

If you install PlexConnect in a device where another service is listening to any of these ports, PlexConnect will not start with the default parameters. Here is what you can do:
### Port 53
A DNS server is already running. You have two options:
1. If you don't need this DNS service, then disable it (in Ubuntu check [this](http://www.ubuntugeek.com/how-to-disable-dnsmasq-in-ubuntu-12-04precise.html) for specific information about dnsmasq and how to disable it)
2. If you need it, then parametrize it to route `trailers.apple.com` and `atv.plexconnect` disable PlexConnect's DNS service (using the `enable_dnsserver = False` parameter in `Settings.cfg`)

### Port 80
A program is already using port 80, you either need to **disable it** or **change the port** it is using.

**The likely candidates:**

* **OSX:** Web server (including Internet sharing being on)

* **Windows:** IIS or other web server  (NB also check windows activation services in services)

* **Linux:** Web server

* **NAS:** Web server (often for web management of the NAS; in this case look to change the port it uses)


**Other programs that may cause you problems with port 80:**

* **Skype** can sometimes hog port 80, go into the advanced connection preferences and disable "use port 80".

* We have had one report of a program hogging port 80 but not showing up using the above because it did not open ports per se, instead it was capturing traffic on port 80 for development testing (a standard user is unlikely to come across this).

**How to find out what program is using port 80:**

* **OSX:** Enter the following (without the quotes) in the terminal "sudo lsof -i -P" and look to see in the output what is using port 80 

* **Windows:** Use the netstat tool in the windows command prompt to let you know which application is already using port 80.

### Port 443
A process is bound to port 443. You need to find the process disable it.

***

[Return to Install Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide)

© 2013 PlexConnect Team