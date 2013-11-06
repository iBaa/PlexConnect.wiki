placeholder, in the meantime please see [here](http://forums.plexapp.com/index.php/topic/82597-how-to-transfer-trailerscer-using-plexconnect-no-usb/).

### Option 1 - Adding Certificate through AppleTV Settings Page
[Original instructions post](http://forums.plexapp.com/index.php/topic/82597-how-to-transfer-trailerscer-using-plexconnect-no-usb/)

1. Copy all three certificate files to default directory (.cer, .pem and .key to assets/certificates)
1. Complete AppleTV configuration steps in the Install Guide (steps 3 & 4 in [Mac](https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Mac) and [Linux](https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Linux) guides, 4 & 5 in [Windows](https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Windows) guide)
1. Go to the AppleTV Settings app
1. Select “General” then scroll the cursor down to highlight “Send Data To Apple”
1. Set "send data to apple" to NO
1. This time press “Play” (not the normal “Select” button) and you will be prompted to add a profile
1. Enter the URL for the .cer file: http://yourIPaddress/trailers.cer (don’t forget to add http:// and use your PlexConnect IP address)