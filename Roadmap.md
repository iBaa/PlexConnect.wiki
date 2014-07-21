If you are a Python developer and want to contribute code then the roadmap below may help you identify specific areas for pull requests.

### PlexConnect 0.4

**Complete:**
* Channels working in MyPlex
* Refresh sections on servers via the ATV (press and hold select when the sections highlighted)
* Validation of settings.cfg file (incorrect settings revert to default)
* Flatten seasons if only one is present 
* Ability to run PlexConnect as a service on Windows (see support/Win folder - note: requires install of pyWin32 for your specific version of Python)
* Create a more relevant template for Home videos sections as opposed to reusing the Movies template
* Support Plex dialogue boxes
* Subtitle renderer
* Stacked files: notify PMS of correct time to resume on other client
* GUI: library view options for Grid, Bookcase

**Known issues:**
* Subtitle renderer: sync issue after RW/FF/jumping in the file - currently blaming PMS/transcoder?!?
* Stacked files: resume into subsequent parts - aTV's "playlist" doesn't seem to support that.

**Not yet started:**
* GUI improvements (possibly including fanart if the bugs can be worked out)
* Option to show numbers (e.g. 8/10) instead of stars for ratings
* Ability to play files from a section or from season one after the other (sequentially or randomly)
* Handle broken channel messages (https://github.com/iBaa/PlexConnect/issues/213)
* Explanations in the settings.cfg file for config options
* Save settings.cfg at periodic intervals


### PlexConnect 0.5 (tentative)

* Ability to delete files from PMS
* Support indexed media files for fwd/rwd previews
* Add "view transcoderstate" at start of playing (/resuming?) media file - similar to clock or end time
* Fling media to PlexConnect (if it can be done well)
* Pseudo random selection on pivot screens for genres (this would be better served based at the PMS end)
* Pressing the play button on a season of a TV show will automatically play the first partially watched / unwatched episode


### Not yet assigned to any point release:


* Built in update mechanism
* Helper application(s) for OSX/Win/Linux
* Global on deck section (aggregated local sections) at root of menu
* MyPlex fast user switching
* Separate media profiles for the ATV2 and ATV3 (reduce probability of transcoding on ATV3
* Utilise GZIP communication PMS->PlexConnect; enable/disable it depending on processor power vs network speed (LAN/WAN)
* Implement log rotation based on date and/or size
* Aperture plugin working
* Music sections working (not sure if this is possible)
* Audio offset option
* Python 3 support


© 2013 PlexConnect Team