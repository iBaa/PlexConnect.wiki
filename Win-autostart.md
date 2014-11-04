If you wish to run PlexConnect as a windows service, so that it automatically starts at boot, you need to download and install [PyWin32](http://sourceforge.net/projects/pywin32/files/?source=navbar).
It is vital that you install the version that corresponds both to the version number of Python installed and whether it was the 32bit or 64bit version of Python (regardless of if you have a 32 bit or 64 bit computer). 

Once you have installed the correct version of PyWin32, ensure PlexConnect is not already running and then look in PlexConnect's "support/Win" directory where there are 4 .bat files that can be used to install/uninstall the service and also to start/stop it once it is installed, e.g. in case you want to update it.

© 2013 PlexConnect Team