![Win](https://f.cloud.github.com/assets/5504298/1209640/be5c06c8-25ed-11e3-85a4-5e577f2c4fd6.png)
### Overview
1. Install Python 2.7.18
2. Extract and run PlexConnect
3. Create Certificates and install them on the AppleTV
4. Run PlexConnect

***

### Guide

1. **Download Python** 2.7.18 Windows Installer [here](https://www.python.org/downloads/release/python-2718/) and install it. PlexConnect will not work with Python 3.X

   **Optional:** To enable fanart support you also need to install Pillow:

      a) Open a CMD window with admin priviledge

      b) Navigate to `C:\Python27`

      c) Give following command `python -m pip install Pillow`

2. **Extract the PlexConnect archive** from the [latest release](https://github.com/iBaa/PlexConnect/releases/latest). We recommend extracting it to "C:\Program Files"; if you are running Windows 7 or later ensure that the directory has the correct read/write permissions.

3. **Generate the SSL Certificates** by following the [Windows Certificate Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Windows-Certificates).

4. **Run PlexConnect** Open a CMD window with admin priviledge, navigate to `PlexConnect` folder and execute "PlexConnect.py".
   Upon first run, Windows may (or may not) prompt you for firewall exceptions - Click "Allow Access"

   ![Windows Firewall](https://f.cloud.github.com/assets/5504298/1209554/ff6cbd30-25eb-11e3-93ce-a839ea124879.png)
   
   You should now see messages like these in the CMD window: 

   ![Windows PlexConnect](https://f.cloud.github.com/assets/5504298/1209555/ff72bbea-25eb-11e3-9085-5ed1b1fad265.png)
   
   Write down the **IP_Self: ###.###.###.###** address as you will need it for the next step.
   
   You can now minimize the CMD window.

   To shut PlexConnect down cleanly use CTRL-C (do not just close the Terminal window).

If you wish to run PlexConnect as a service, so that it automatically starts at boot, see [here](https://github.com/iBaa/PlexConnect/wiki/Win-autostart).

   For manual configuration and advanced features see the [Advanced Settings page.] (https://github.com/iBaa/PlexConnect/wiki/Settings-for-advanced-use-and-troubleshooting)

***

[Return to Install Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide)
