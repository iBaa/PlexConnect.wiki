### **Ensuring that your PlexConnect machine always has the same IP address**

In order for PlexConnect to work the ATV has to have its DNS server changed to the IP address of the device running the PlexConnect application.
In order to ensure that the device's IP does not change you need to need to either set a DHCP reservation or static IP in your router for the device and then make a note of it. [Click here for a Lifehacker guide on how to set this up.](http://lifehacker.com/5822605/how-to-set-up-dhcp-reservations-so-you-never-have-to-check-an-ip-address-again)


### **Configuring your ATV**

On the main screen of your ATV select the 'settings' button:

![5.2 main screen](https://f.cloud.github.com/assets/4106425/523242/2ff55326-c0a3-11e2-868e-5f53b80a83b8.png)


On the settings screen of your ATV select the 'general' button:

![5.2 settings - general button](https://f.cloud.github.com/assets/4106425/523241/2ff2b396-c0a3-11e2-8176-6d14b6e13e6b.png)


On the general screen of your ATV select the 'network' button:

![5.2 general - network button](https://f.cloud.github.com/assets/4106425/523244/2ffc5e82-c0a3-11e2-9183-e0fb560f59da.png)


On the network screen of your ATV select the 'ethernet button' (if you are connected via wireless then select that instead):

![5.2 select network connection ethernet](https://f.cloud.github.com/assets/4106425/523245/2ffc5e14-c0a3-11e2-82f3-3b588b2698e8.png)


Make a note of the current DNS server as this is needed for one of the optional steps in the advanced setup options, then click on the 'configure DNS' button:

![5.2 note current DNS and select configure DNS](https://f.cloud.github.com/assets/4106425/523243/2ffb9ab0-c0a3-11e2-904f-745eb7fcef7a.png)


On the 'configure DNS' screen click on the 'manually' button:

![5.2 select to configure DNS manually](https://f.cloud.github.com/assets/4106425/523246/3005858e-c0a3-11e2-9524-f0244decdf02.jpg)


On the 'configure DNS' screen change the IP address to that of the local IP of the device that you are running the PlexConnect application on and then click on the 'done' button (if you are using a firmware prior to 5.2 it may ask you to configure the IP address of your router and the subnet mask, leave them unchanged):

![5.2 configure your PlexConnect device local IP as the new DNS server value](https://f.cloud.github.com/assets/4106425/523248/300909de-c0a3-11e2-8b09-de46cd91cce1.png)


It should return you to the previous network configuration screen, check that the DNS server is set to manual and that the IP address is now that of the machine that you are running PlexConnect on:

![5.2 check DNS server is now pointing at your PlexConnect device](https://f.cloud.github.com/assets/4106425/523247/300b03ec-c0a3-11e2-8c90-8aedf88e9a21.png)


### **Downloading, installing and configuring PlexConnect**

1. PlexConnect 0.1 can be downloaded from [here](https://github.com/iBaa/PlexConnect/archive/v0.1-iOS-pre5.1.zip). If you want to live life on the bleeding edge and have aTV firmware 5.1 or newer you can download the latest zip from Github [here](https://github.com/iBaa/PlexConnect/archive/XML_templates.zip).
NB do not expect support on any branches as they are either running test or outdated code.

1. Once you have downloaded the zip file, place it in a directory of your choosing on the machine you wish to run PlexConnect on and unzip it.

1. Open a terminal window and change its directory to that of the PlexConnect folder, either by:

* typing "cd", without the quotes, hitting space, then dragging the folder to the terminal window and hitting the return/enter key 

or 
* by enabling the really useful ['new terminal at folder' right click command](http://osxdaily.com/2011/12/07/open-a-selected-finder-folder-in-a-new-terminal-window/)) and utilising that.

1. Type "sudo ./PlexConnect.py", without the quotes and hit return.

1. It will then ask to enter your password for your Mac, so enter this and hit return **(NB it will not show anything as you type!)**.

1. You should see output in the terminal as PlexConnect starts.

1. Open the Trailer application on your ATV and you should see the PlexConnect interface appear.

1. Enjoy

**NB if you have any issues please refer to [this](https://github.com/iBaa/PlexConnect/wiki/How-to-report-an-issue) before posting.**

### **Advanced settings**
[How to edit the new advanced settings.](https://github.com/iBaa/PlexConnect/wiki/Settings-for-advanced-use-and-troubleshooting).