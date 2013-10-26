![Linux](https://f.cloud.github.com/assets/5504298/1209641/be5c9304-25ed-11e3-9a6b-fa397d523dc7.png)
### Overview
Because your specific Linux implementation can vary wildly from others, this guide is just a general overview. 
A fantastic thread by Wilsoncd2 can be found [here] (http://forums.plexapp.com/index.php/topic/71220-linux-install-for-plex-connect/?hl=linux) which may provide ideas for your Linux configuration.

1. Extract PlexConnect
2. Create Certificates and install them on the AppleTV and PlexConnect server
3. Run PlexConnect
4. Configure and test your AppleTV

***

### Guide

1. **Extract the PlexConnect** archive you [downloaded earlier] (https://github.com/iBaa/PlexConnect/archive/master.zip). Place the folder in a location of your choosing.


2. **Generate the SSL Certificates**. Certificates can be generated using Linux but you must use the [network method](https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Certificate-via-Network) to actually install the certificate on the AppleTV as there is no native Apple Configurator tool available for Linux.  
   Use the [Mac Certificate Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Mac-Certificates) or try the alternative below.

3. **Run PlexConnect** by first opening a terminal window, cd to your install path, then type the following: 
> sudo ./PlexConnect.py

   Provide your Administrator password to complete PlexConnect startup.

   You should now see messages like these in the terminal window: (Mac images shown, Linux will be similar)
![PlexConnect Terminal](https://f.cloud.github.com/assets/5504298/1209300/0e290d66-25e6-11e3-9aa4-5cb8809e3958.png)
   Write down the **IP_Self: ###.###.###.###** address as you will need it for the next step.
   
   You can now minimize the Terminal window.

   For manual configuration and advanced features see the [Advanced Settings page.] (https://github.com/iBaa/PlexConnect/wiki/Settings-for-advanced-use-and-troubleshooting)

4. **Configure the AppleTV** for PlexConnect

   ![AppleTV](https://f.cloud.github.com/assets/5504298/1211909/a3824f56-2610-11e3-9524-7373ac18a3b3.png)

   -[AppleTV Ethernet Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-AppleTV-Ethernet)

   -[AppleTV Wi-Fi Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-AppleTV-Wifi)

***

### Alternative method to get the certificates into your Apple TV

An alternative to using a Windows or Mac machine to transfer the certificate to the AppleTV is to have the Certificate served directly to the AppleTV through its Settings Page and the built-in WebServer in PlexConnect.

[Original instructions post](http://forums.plexapp.com/index.php/topic/82597-how-to-transfer-trailerscer-using-plexconnect-no-usb/)

1. Copy all three certificate files to default directory (.cer, .pem and .key to assets/certificates)
1. Complete AppleTV configuration steps in the Install Guide (steps 3 & 4 in [Mac](https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Mac) and [Linux](https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Linux) guides, 4 & 5 in [Windows](https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Windows) guide)
1. Go to the AppleTV Settings app
1. Select “General” then scroll the cursor down to highlight “Send Data To Apple”
1. Set "send data to apple" to NO
1. This time press “Play” (not the normal “Select” button) and you will be prompted to add a profile
1. Enter the URL for the .cer file: http://yourIPaddress/trailers.cer (don’t forget to add http:// and use your PlexConnect IP address)

[Return to Install Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide)

© 2013 PlexConnect Team