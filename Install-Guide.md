### Preflight Checklist
Before you begin...
- Ensure your AppleTV is on one of the [supported firmwares] (https://github.com/iBaa/PlexConnect/wiki/Supported-Apple-TV-devices-and-firmwares).
- Ensure you have Python 2.7.9+ installed - eg. OSX 10.7+ has this pre-installed. **(python 3.x is not supported)**.
- [Download the latest version of PlexConnect] (https://github.com/iBaa/PlexConnect/archive/V0.7.2.zip).
- Ensure your PlexConnect machine has a fixed IP - ie. set an IP reservation on your DHCP master. See this [Lifehacker Guide] (http://lifehacker.com/5822605/how-to-set-up-dhcp-reservations-so-you-never-have-to-check-an-ip-address-again) for additional hints.
- Ensure a recent [Plex Media Server] (https://www.plex.tv) is installed, running and has access to all your media.


### Setup your Host

| Mac        | Windows           | Linux           |
|:-------------:|:-------------:|:-------------:|
| [![Mac](https://f.cloud.github.com/assets/5504298/1209642/be6264be-25ed-11e3-8ec5-d111547a50b3.png)] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Mac) | [![Win](https://f.cloud.github.com/assets/5504298/1209640/be5c06c8-25ed-11e3-85a4-5e577f2c4fd6.png)] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Windows) | [![Linux](https://f.cloud.github.com/assets/5504298/1209641/be5c9304-25ed-11e3-9a6b-fa397d523dc7.png)] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Linux) |

| Apple TV3  | Synology          | QNAP            |
|:-------------:|:-------------:|:-------------:|
| [![ATV3](https://user-images.githubusercontent.com/6073615/73379699-a5216180-42ba-11ea-8d12-dc7ea74fe5ca.png)] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-AppleTV-3) | [![Syno](https://user-images.githubusercontent.com/6073615/73380437-f4b45d00-42bb-11ea-8bc3-a754bd930457.png)] (https://forums.plex.tv/t/plexconnect-on-synology/37134) | [![Qnap](https://user-images.githubusercontent.com/6073615/73380445-f847e400-42bb-11ea-978d-9f2f32a41f69.png)] (https://forums.plex.tv/t/plexconnect-running-on-a-qnap-nas/35603/129) |

- [Additional Guides and Reference] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Additional-Guides)
- [Advanced Settings] (https://github.com/iBaa/PlexConnect/wiki/Settings-for-advanced-use-and-troubleshooting)


### Setup your aTV

![AppleTV](https://f.cloud.github.com/assets/5504298/1211909/a3824f56-2610-11e3-9524-7373ac18a3b3.png)

- DNS Configuration: [AppleTV on Ethernet] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-AppleTV-Ethernet) or [AppleTV Wi-Fi] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-AppleTV-Wifi)
- Certificate Installation: [Network via PlexConnect (preferred)] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Certificate-via-Ethernet) or [USB / iPhone Configuration Utility] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide-Certificate-via-USB)
- PlexConnect parametrization: open `trailers` (no plex libraries will be shown) and navigate to the right until `Settings`. Then login with your plex account

After these actions plex libraries should be visible. If not please read [Q7 in the forum](https://forums.plex.tv/t/plexconnect-faqs/210620#Q7)

### Troubleshooting
FAQ and (more specific) common issues...
- Empty libraries: if the ATV is not signed-in to plex.tv you need to authorize the PlexConnect IP, as well as ATV IP, using Plex Media Server network settings 
- [Frequently Asked Questions] (https://github.com/iBaa/PlexConnect/wiki/FAQ-and-known-issues)
- [Port ### already in use] (https://github.com/iBaa/PlexConnect/wiki/Port-%23%23%23-already-in-use)
- [Failed to access certificate] (https://github.com/iBaa/PlexConnect/wiki/Failed-to-access-certificate)

Submitting issues (please do not submit issues in Github)...
- [Report an issue] (https://forums.plex.tv/tags/c/third-party/apps-tools/plexconnect)

Community help...
- [The PlexConnect forum] (https://forums.plex.tv/tags/c/third-party/apps-tools/plexconnect)