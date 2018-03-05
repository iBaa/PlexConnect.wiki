### For jailbroken ATVs please see the "/support/aTV_jailbreak" folder within the PlexConnect folder.

### For non-jailbroken ATVs
It is not possible to change icon names but you can change the icon image of the intercepted app. This should be consistent with other parameters in `Settings.cfg`. By default `trailers` and its icon are intercepted. This is the procedure:

   1. Unplug Internet cable from your modem/router, otherwise ATV will pull the icon from apple site
   2. On your ATV go to general and reset to factory settings. The ATV will reboot, and after setting language and other parameters, you will be presented with a screen with just `Computers` and `Settings` on it
   3. Setup DNS Settings to use PlexConnect's IP address
   4. Reboot the ATV and only two icons apear (`Computers` and `Settings`)
   5. Connect internet cable to your modem/router. After some seconds all icons will appear, including the Plex icon
   6. Update remaining ATV settings (displayed apps, dolby, time zone, bluetooth pairings, atv name, etc) and load certificates (all this was cleared by the reset process)

### What if I want to intercept another app and not trailers ?

You can do it, but before running the above procedure you need to edit `Settings.cfg` and restart PlexConnect. Here is an example:
```
intercept_atv_icon = True
icon = com.wsjlive.appletv.v2
hosttointercept = video-api-secure.wsj.com
certfile = /share/PlexConnect/certificates/marketwatch.pem
```
These are the hosts/icons that you can can intercept:
```
'www.icloud.com': 'iMovieNewAuth'
'atv.hbogo.com': 'vega'
'atv.qello.com': 'qello'
'a248.e.akamai.net': 'hulu'
'appletv.vevo.com': 'com.vevo.appletv'
'apps.sho.com': 'com.smithsonian.appletv'
'appletv.watchdisneyjunior.go.com': 'com.disney.junior.appletv'
'appletv.watchdisneychannel.go.com': 'com.disney.channel.appletv'
'appletv.watchdisneyxd.go.com': 'com.disney.xd.appletv'
'ssl.weather.com': 'com.weather.appletv'
'video-api-secure.wsj.com': 'com.wsjlive.appletv.v2' (or 'WSJ_Live-V2' in older firmwares)
'trailers.apple.com': 'movie-trailers'
'secure.showtimeanytime.com': 'com.showtime.appletv'
'vimeo.com': 'vimeo'
'd6mhwe3a8uvr5.cloudfront.net': 'skynews'
'video.pbs.org': 'com.pbs.appletv'
'neulion-a.akamaihd.net': 'com.mlssoccer.appletv'
'itunesconnect.apple.com': 'iTunesConnect'
'abcnews.go.com': 'com.abcnews.appletv'
'atvapp.willow.tv': 'com.willowtv.appletv'
'player.aetndigital.com': 'com.aenetworks.lifetime.appletv'
'www.crunchyroll.com': 'crunchyroll'
'watchabc.go.com': 'com.abc.appletv.v2'
'appletv.redbull.tv': 'com.redbulltv.appletv'
'neulion-a.akamaihd.net': 'NHL'
'appletv.cnbc.com': 'com.cnbc.appletv'
'appletv.now.nfl.com': 'com.nfl.now.appletv'
'secure.net.wwe.com': 'com.wwe.appletv.v2'
'api-global.netflix.com': 'netflix'
'player.aetndigital.com': 'com.aenetworks.appletv'
's.yimg.com': 'com.yahoo.screen.appletv'
'kids.pbs.org': 'com.pbskids.appletv.v2'
'kortv.com': 'com.wkntv.appletv'
'appletv.crackle.com': 'com.crackle.appletv.v2'
'd1d0j1u9ayd8uc.cloudfront.net': 'com.acc.appletv'
's.cdn.turner.com': 'nba'
'player.aetndigital.com': 'com.aenetworks.history.appletv'
'aptve.foxneodigital.com': 'com.foxnow.appletv'
'appletv.flickr.com': 'flickr'
'a248.e.akamai.net': 'carterville'
'securea.mlb.com': 'flagstaff'
'mobapi.bloomberg.com': 'com.bloomberg.appletv'
'aptve-fx.foxneodigital.com': 'com.fxnow.appletv'
'festival.itunes.apple.com': 'com.festival.appletv'
's.aolcdn.com': 'com.aolon.appletv'
```