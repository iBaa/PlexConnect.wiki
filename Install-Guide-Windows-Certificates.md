![iPhoneConfigUtil](https://f.cloud.github.com/assets/5504298/1210527/1b4ea46e-25fb-11e3-91d5-ffb0184f6dad.png)

This guide is used with the permission of Paul Kehrer. See the original [blog here] (http://langui.sh/2013/08/27/appletv-ssl-plexconnect/).

Apple uses both HTTP and HTTPS traffic for the official Trailers application. For PlexConnect to function we must generate and install a certificate on both the AppleTV and the PlexConnect server.

## Depending on your version you can add the certificate to your AppleTV in two ways:

### Option 1 - Adding Certificate through AppleTV Settings Page
[Original instructions post](http://forums.plexapp.com/index.php/topic/82597-how-to-transfer-trailerscer-using-plexconnect-no-usb/)

1. Copy all three certificate files to default directory (.cer, .pem and .key to assets/certificates)
1. Complete AppleTV configuration steps in the Install Guide (steps 3 & 4 in [Mac](https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Mac) and [Linux](https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Linux) guides, 4 & 5 in [Windows](https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Windows) guide)
1. Go to the AppleTV Settings app
1. Select “General” then scroll the cursor down to highlight “Send Data To Apple”
1. Set "send data to apple" to NO
1. This time press “Play” (not the normal “Select” button) and you will be prompted to add a profile
1. Enter the URL for the .cer file: http://yourIPaddress/trailers.cer (don’t forget to add http:// and use your PlexConnect IP address)

### Option 2 - Copy the certificate directly into the AppleTV through USB

***

### Download and install the iPhone Configuration Utility
[iPhone configuration Utility for Windows 3.6.2] (http://support.apple.com/kb/DL1466)

***

### Create the Certificate
Download and install [OpenSSL] (http://slproweb.com/products/Win32OpenSSL.html) (choose the Win32 Light version). Then run the following commands in a cmd prompt window. This will work with a default OpenSSL win32 install, but you need to run cmd with administrator privileges (right click run as administrator):
> C:\OpenSSL-Win32\bin\openssl.exe req -new -nodes -newkey rsa:2048 -out C:\trailers.pem -keyout C:\trailers.key -x509 -days 7300 -subj "/C=US/CN=trailers.apple.com" -config C:\OpenSSL-Win32\bin\openssl.cfg

Next run this:
> C:\OpenSSL-Win32\bin\openssl.exe x509 -in C:\trailers.pem -outform der -out C:\trailers.der


And finally run this (the word “type” is part of the command, paste this entire command into your cmd prompt)
> type C:\trailers.key >> C:\trailers.pem


3 files should now be in the root of your C: drive (trailers.pem, trailers.key, and trailers.der). We’ll be using them shortly.

***

### iPhone Configuration Utility
First, double click the trailers.der file and then click "Install Certificate" to install it to your local certificate store. 
Next, open the iPhone Configuration Utility and click Configuration Profiles on the left, then click new. Fill in the Name and Identifier with whatever names you want and then scroll down on the left pane and choose Credentials. Click Configure and add the “trailers.apple.com” certificate (or if you named it differently pick appropriately. At this point you’ll have something that looks like this: (Mac images shown, workflow is identical in Windows)

![iPhone Configuration Utility](https://f.cloud.github.com/assets/5504298/1203908/5f874e24-255b-11e3-9fc5-c22627f67bf7.png)

***

### Install the profile on the AppleTV
First, plug AC power into the AppleTV. Next, connect your AppleTV to your computer using the microUSB cable. You must have the AppleTV plugged into power when you do this or else it will enter recovery mode. Once it sees the device click on it on the left, then click the Configuration Profiles tab, and finally click install next to the configuration profile you want to install. (Mac images shown, workflow is identical in Windows)

![iPhone Configuration Utility](https://f.cloud.github.com/assets/5504298/1203907/5f81b3ba-255b-11e3-992e-0cc74e47009d.png)

***

### Add the Certificate to PlexConnect

Place the trailers.pem file into the following folder:
> &lt;your plexconnect install folder&gt;\assets\certificates\trailers.pem

![PEM-Win](https://f.cloud.github.com/assets/5504298/1211735/20ae2188-260e-11e3-8109-0c98ebd28b8e.PNG)

***

[Return to the Windows Install Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Windows)

© 2013 PlexConnect Team