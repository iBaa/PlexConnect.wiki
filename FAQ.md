## Misc / unsorted

* **How do i report an issue?:**
Click [here](https://github.com/iBaa/PlexConnect/wiki/How-to-report-an-issue).

* **Is PlexConnect free?:**
Yes. Gratifications are welcome, though. Thinking about a beer process.

* **Can i use PlexConnect without a jailbreak?:**
Yes, as there is no installation required on the ATV. Install PlexConnect on a supported device, configure it and then change the ATV's DNS server setting to point to that machine.

* **Can i run PlexConnect on my device?:**
See [here](https://github.com/iBaa/PlexConnect/wiki/Supported-operating-systems-for-application-install) for supported devices

* **Can i run PlexConnect on a different port number?:**
No, it needs to run on port 80. If you are running a web server already on port 80 then change that instead or look in the forum for some other workarounds.

* **Can i run PlexConnect on a different device to my Plex media server?:**
Yes, this is now supported.

* **What ATV generations do you support?:**
The ATV2 and ATV3.

* **What ATV firmwares do you support (and why not pre 5.0)?:**
Firmwares 5.0-5.2.1 are supported. Pre 5.0 firmwares are not supported as they do not have a dedicated Trailers application. 

* **What is the latest version of PlexConnect and where can I download it?**
The latest point release can always be found [here](https://github.com/iBaa/PlexConnect/wiki/Releases).
NB the first point release has not yet been made but you can grab the source from Github.

* **Do you have a roadmap I can see?**
Yes click [here](https://github.com/iBaa/PlexConnect/wiki/Roadmap)

* **Can i run PlexConnect on a different machine to the one running my Plex media server (PMS)?:**
Yes.

* **Do i need to install Python?:**
Python comes preinstalled on OSX.
If you are running Windows you will need to install [Python 2.x](http://www.python.org/download/) (minimum 2.5).
Python 3.x is **not** supported.

* **Are there plans for standalone application installers rather than source code?:**
Yes, we are looking to do this for point releases.

* **I use a WiFi extender, will PlexConnect still work?:**
Yes.

* **I have multiple ATV's in my house, will PlexConnect work?:**
We want to get this working soon, at the moment you can only use one at a time.

* **I have multiple Plex media servers in my house, will PlexConnect work?:**
Yes (but you may have to go to PlexMedia Server web -> Settings -> myPlex and uncheck "Require authentication on local networks" if you find you have problems - at least until MyPlex support is added).

* **I miss being able to use the ATV's trailers application:**
You can always install the [IMDB trailers channel](http://forums.plexapp.com/index.php/topic/69555-channels-whats-required-to-make-them-work/?p=406126) on your PMS (it is one of the channels that is currently working with PlexConnect).

## anything DNS

* **I use services such as Unblock-US to access regionally restricted content, will PlexConnect still work?:**
Yes, just set your DNS server in PlexConnect's "Settings.py" file to your unblock service rather than your ISP's DNS server.

* **My ATV native applications are working much slower when i use PlexConnect:**
Change the DNS server setting in PlexConnect to that of your usual DNS server (it is set to Google's DNS server by default; this may cause slowness on the other native applications as it masks your geographical location to content delivery networks)

## GUI / look&feel

* **Can i view the TV section in grid form?:**
Yes you can switch between list and grid view in the settings screen.

* **Can i view the movie section in list form?:**
Yes you can switch between list and grid view in the settings screen.

* **I like the actors thumbnails but why do i only get them for some actors?:**
PlexConnect will download thumbs that are available, for those that are not it uses a generic icon. If you are not seeing any try changing the priority for your metadata in PMS.

* **Can i manually change the watched/unwatched status of a file?:**
Yes, hold down select to do this. This can be done on movies, TV episodes, TV seasons or TV shows.

* **Can i use the iOS/Android Plex client to control PlexConnect?:**
Not currently.

* **Can i change the Trailer icon to a PlexConnect one?:**
This is only possible if you have a jailbroken ATV.
If you want to try then click [here](https://github.com/iBaa/PlexConnect/wiki/Changing-the-Trailer-app-icon)

* **Why can i not have wrap around scrolling on the ATV menus:**
This is a limitation of the ATV firmware.

## Playback

* **Since i updated to the latest source code my videos all play back in stereo:**
This is due to the change to the new Plex universal transcoder. It looks for a profile for your ATV2 or ATV3 on the PMS, which currently does not exist, so falls back to the generic iOS one. The next Plex media server (PMS) release will bring back multi channel audio so hang tight. UPDATE: The latest version now supports multi channel audio again (ensure you enable "Dolby Digital during AirPlay" under the PMS advanced preferences).

* **How can i choose a different audio track?:**
Yes, this is possibly on the pre-play screen.

* **Does PlexConnect support DTS audio?:**
No because the ATV firmware does not natively support it.

* **Does PlexConnect support 24p framerate playback for films**
No, because the ATV's native player does not support this.

* **Do subtitles work and how do i select them?:**
Yes, select them on the pre-play screen.

* **Can i change the subtitles size?:**
Yes, you can make them bigger or smaller in the settings screen.

* **Do stacked files work?:**
Support for stacked files, where a film is split into multiple parts, is not yet available. We do plan to add support for this in a future version.

* **Can i force a certain quality for transcoded media?:**
Yes, you change this in the settings screen.

* **Can i play DRM'ed video files i bought with iTunes?:**
Yes, unlike the other Plex clients, PlexConnect is capable of playing video content that you have bought in iTunes, as it uses the ATV's native media player.

* **Can PlexConnect output 3D content?:**
Yes, see [this post](http://forums.plexapp.com/index.php/topic/70868-3d-1080ip-sbshbs-possible-with-plexclientconnect-on-atv/) for details.

* **I have multiple versions of the same episode or film, why does this make PlexConnect crash when i try to play one?**
Support for choosing which file to play when you have multiple versions of the same film/episode is not yet available, testing shows that currently it is a bit hit or miss as to whether the file will play. We do plan to add support for selecting the file as on the desktop client.

## Plex Sections / Plugins / Channels

* **My Plex Music section does not work:**
This is a known issue.

* **My Plex Home Movies section does not work:**
This should now be working if you are on the latest source code.

* **One of my channels i have installed on my Plex Media Server does not work:**
Channels are not yet supported, although a number of them do work. 
Once we get channels working please do not report any problems with channels unless you have tested that they work fully on the Plex desktop client first.

* **The Aperture plugin does not work:**
This is a known issue.

* **The iTunes audio plugin does not work:**
This is a known issue.

* **The iTunes video plugin does not work:**
This is a known issue.

## MyPlex

* **Is MyPlex supported:**
Not currently but we would like this to be a feature too.

## Error messages
* **"WebServer : Failed to connect to port 80 (http): [Errno 48] Address already in use"**
You have a program already using port 80, see [here](https://github.com/iBaa/PlexConnect/wiki/Port-80-already-in-use) for more details.

* **"DNSServer : Failed to create socket on UDP port 53: [Errno 48] Address already in use"**
You are already running a DNS server, see [here](https://github.com/iBaa/PlexConnect/wiki/Port-53-already-in-use) for more details.