![Mac](https://f.cloud.github.com/assets/5504298/1209642/be6264be-25ed-11e3-8ec5-d111547a50b3.png)
### Overview
1. Extract PlexConnect
2. Create Certificates and install them on the AppleTV and PlexConnect server
3. Run PlexConnect
4. Configure and test your AppleTV

***

### Guide

1. **Extract the PlexConnect archive** you [downloaded earlier] (https://github.com/iBaa/PlexConnect/archive/master.zip). We recommend extracting the folder, then dragging the extracted folder to "Applications".

2. **Generate the SSL Certificates** by following the [Mac Certificate Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Mac-Certificates).

3. **Run PlexConnect** by first opening a terminal window (Applications -> Utilities -> Terminal), then type the following: 
> sudo "/Applications/PlexConnect-master/PlexConnect.py"

   Provide your Administrator password to complete PlexConnect startup.

   You should now see messages like these in the terminal window:
![PlexConnect Terminal](https://f.cloud.github.com/assets/5504298/1209300/0e290d66-25e6-11e3-9aa4-5cb8809e3958.png)
   Write down the **IP_Self: ###.###.###.###** address as you will need it for the next step.
   
   You can now minimize the Terminal window.

   For manual configuration and advanced features see the [Advanced Settings page.] (https://github.com/iBaa/PlexConnect/wiki/Settings-for-advanced-use-and-troubleshooting)

4. **Configure the AppleTV** for PlexConnect

   ![AppleTV](https://f.cloud.github.com/assets/5504298/1211909/a3824f56-2610-11e3-9524-7373ac18a3b3.png)

   -[AppleTV Ethernet Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-AppleTV-Ethernet)

   -[AppleTV Wi-Fi Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-AppleTV-Wifi)

***

[Return to Install Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide)

© 2013 PlexConnect Team