![AppleTV](https://f.cloud.github.com/assets/5504298/1211909/a3824f56-2610-11e3-9524-7373ac18a3b3.png)

Now that PlexConnect is started and running it's time to complete the installation by configuring the AppleTV.
- **NOTE:** The AppleTV must be on the same network as the PlexConnect server.

### Wifi Configuration
1. Choose **Settings > General > Network > Wi-Fi. Then Choose your Wi-Fi network Name**
   ![WifiSettings](https://f.cloud.github.com/assets/5504298/1212707/f6ff1694-261c-11e3-9a3f-329361501594.png)
   
2. Change the DNS setting from **"Automatic" to "Manual".**
   ![WifiDNS](https://f.cloud.github.com/assets/5504298/1212706/f70186ae-261c-11e3-8264-07cc195658da.png)

3. Enter the **IP of your PlexConnect server** as the DNS.
  - Find your PlexConnect IP from the terminal/CMD window.
   
   ![SelfIP](https://f.cloud.github.com/assets/5504298/1218082/f3cc6fe2-26b4-11e3-9ab9-a8c475614992.png)
   - Then set the AppleTV's DNS to the PlexConnect IP.
   
   ![DNSIP](https://f.cloud.github.com/assets/5504298/1212708/f702d05e-261c-11e3-8f8d-0da04399c623.png)

***

### Install the certificate to your AppleTV

If you followed the USB installation instructions from the certificate page this step is not necessary.

[Original Instructions Post] (http://forums.plexapp.com/index.php/topic/82597-how-to-transfer-trailerscer-using-plexconnect-no-usb/)

1. Go to the AppleTV settings menu. 
2. Select “General” then scroll the cursor down to highlight “Send Data To Apple” and set to "No".
3. With "Send Data To Apple" highlighted, press “Play” (not the normal “Select” button) and you will be prompted to add a profile.
4. Enter: "http://**IP of your PlexConnect server**/trailers.cer".

***

### Test PlexConnect

Open **Trailers** and confirm your Plex library displays
   
   ![Trailers](https://f.cloud.github.com/assets/5504298/1212813/ab9d7306-261e-11e3-84cf-fff857536f61.png)

***
[Return to Home] (https://github.com/iBaa/PlexConnect/wiki)

© 2013 PlexConnect Team