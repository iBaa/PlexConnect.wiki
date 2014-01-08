![Win](https://f.cloud.github.com/assets/5504298/1209640/be5c06c8-25ed-11e3-85a4-5e577f2c4fd6.png)
### Overview
1. Install Python 2.7.X
2. Extract and run PlexConnect
3. Create Certificates and install them on the AppleTV
4. Run PlexConnect
5. Configure and test your AppleTV

***

### Guide

1. **Download Python** 2.7.X Windows Installer [here](http://www.python.org/download/) and install it.

   **NOTE:** Please ensure the correct version is installed, PlexConnect will not work with Python 3.X.

2. **Extract the PlexConnect archive** you [downloaded earlier] (https://github.com/iBaa/PlexConnect/archive/master.zip). We recommend extracting it to "C:\Program Files" or "C:\Program Files (x86)" on x64 systems; if you use either of these folders and are running Windows 7 or later ensure that the directory has the correct read/write permissions.

3. **Generate the SSL Certificates** by following the [Windows Certificate Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Windows-Certificates).

4. **Run PlexConnect** by double-clicking "PlexConnect.py" from your installed folder.
   Upon first run, Windows will prompt you for firewall exceptions - Click "Allow Access"

   ![Windows Firewall](https://f.cloud.github.com/assets/5504298/1209554/ff6cbd30-25eb-11e3-93ce-a839ea124879.png)
   
   You should now see messages like these in the CMD window: 

   ![Windows PlexConnect](https://f.cloud.github.com/assets/5504298/1209555/ff72bbea-25eb-11e3-9085-5ed1b1fad265.png)
   
   Write down the **IP_Self: ###.###.###.###** address as you will need it for the next step.
   
   You can now minimize the CMD window.

   For manual configuration and advanced features see the [Advanced Settings page.] (https://github.com/iBaa/PlexConnect/wiki/Settings-for-advanced-use-and-troubleshooting)

5. **Configure the AppleTV** for PlexConnect

   ![AppleTV](https://f.cloud.github.com/assets/5504298/1211909/a3824f56-2610-11e3-9524-7373ac18a3b3.png)

   -[AppleTV Ethernet Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-AppleTV-Ethernet)

   -[AppleTV Wi-Fi Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-AppleTV-Wifi)

***

[Return to Install Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide)

© 2013 PlexConnect Team