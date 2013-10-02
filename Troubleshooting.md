# Common error messages

**"WebServer : Failed to connect to port 80 (http): [Errno 48] Address already in use"**

You have a web server, such as Apache or IIS, already using port 80, see [here](https://github.com/iBaa/PlexConnect/wiki/Port-80-already-in-use) for more details. You can do one of the following:

1. Configure that existing web server to use another port
1. If you know what you are doing disable the PlexConnect web server (in settings.cfg) and configure a virtual host and reverse proxy for your existing web server


**"DNSServer : Failed to create socket on UDP port 53: [Errno 48] Address already in use"**

You are already running a DNS server, see [here](https://github.com/iBaa/PlexConnect/wiki/Port-53-already-in-use) for more details. You can do one of the following:

1. Disable you existing DNS server 
1. If you know what you are doing disable the PlexConnect DNS server (in settings.cfg) and configure your existing DNS server for trailers.apple.com

# Symptons

**"PlexConnect does not show the posters for your films and may error when trying to play media"**

If you are running VMWare instances with certain network adaptor configurations then PlexConnect auto discovery can get  confused and bind to the wrong IP. In settings.cfg disable GDM auto discovery and hard code the PMS IP and port to resolve this issue.

**You get trailers unavailable and a "XMLConverter: HTTP response error: 401 Unauthorized" error in the log**

This is due to the fact that MyPlex support is not yet implemented and so it can authenticate. You need to do **one** of the following:

1. Go into Plex web, turn on advanced settings, go into the MyPLex settings section and untick "Require authentication on local networks".
1. Go to your Media Manager on the server under settings, show advance settings, network, put in the ip of your apple tv in list of networks that are allowed without auth. 

© 2013 PlexConnect Team