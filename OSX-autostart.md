PlexConnect can be set, via launchctl, to automatically start on bootup of your Mac and run silently in the background (no terminal window showing).

NB ensure that you have PlexConnect fully working before setting it up to automatically start at boot.

1. ensure that PlexConnect is not running
2. open a terminal window and navigate to the "OSX" folder in your PlexConnect "support" folder (you can do this by typing "cd", hitting the spacebar, dragging the OSX folder to the terminal window and hitting enter)
3. enter the following (without the quotes) "sudo ./install.bash" and then enter your administrator password at the prompt (you will not see any characters appear)
4. enjoy

NB If you need to ever stop PlexConnect, eg wanting to update, follow the instructions above but replace the "sudo ./install.bash" with "sudo ./uninstall.bash"

NB There is currently an issue with the above method for hackintosh users, there is a workaround [here](https://forums.plex.tv/index.php/topic/88154-how-can-i-autostart-plexconnect-with-new-daemon/?p=581421) that can be used whilst we find a root cause.