# Re Image-a-Raspberry-PI
  A step-by-step guide to re-image a Raspberry Pi to use it for another project. 

Equipment needed for the project:
  Laptop or desktop computer
  Raspberry PI and Power adapter
  Micro SD
  Micro to USB adapter
  Ethernet Cable
  Raspberry PI Image-r software

Steps to install and setup image-r
  1. Go to https://www.raspberrypi.com/software/ and download the Image-r software
  2. Open the image-r software and follow the install wizard.

Steps to flash the Micro SD
  1. Open the image-r software.
  2. Select your Raspberry PI device and select next.
  3. Select the OS you want to install, If you want to install the Headless version choose Raspberry PI OS (other) then select the Lite          version of your choice and select next.
  4. Connect the Micro SD to your computer.
  5.  Make sure the "Exclude system drives" is selected, select the Micro SD then select next.
  6.  Enter the Username and Password you would like to use (save these, you will need then to log in to the Raspberry PI) and select next.
  7.  Enter the Host-name for your Raspberry PI ( This is the name of your Raspberry PI that will show up on your local network) and select       next.
  8.  Select your National capital, Time zone, Keyboard layout then select next.
  9.  Enter the
  10.  Enter your local networks WiFi SSID (WiFi name) and password so the Raspberry PI will automatically connect during boot then select         next.
  11.  If you want to enable remote connection VIA SSH select the "Enable SSH" slider and choose your preferred authentication method (            Password authentication is the most commonly used method) then select next.
  12.  Enable Raspberry PI connect ( this is an optional remote access service provided by Raspberry PI that allows you to connect yo your         Raspberry PI away from your local network VIA a web browser or Command Line, this also exposes your Raspberry PI to external                networks) then select next.
  13.  Review the configurations you've set for your Raspberry PI and select write when ready.
  14.  A warning will show notifying you that "You are about to ERASE all data on" Mass Storage Device, This action is PERMANENT and CANNOT        be undone" select I UNDERSTAND, ERASE AND WRITE.
  15.  At this point the Image-r will start writing the OS and all of the configurations to the Micro SD.
  16.  After the writing is complete you will be presented with the "Write Complete!" screen, select Finish then eject the Micro SD and            plug it into your Raspberry PI.

Accessing Your Raspberry PI
  1. Connect your Raspberry PI to a power supply.
  2. Connect an Ethernet cable into the Raspberry PI and the other end into you router.
  3. On your laptop or desktop open a terminal or command line session.
  4. If you have access yo your router via app or web browser look at the connected devices and notate the IP Address of your Raspberry PI
  5. Enter the command <ssh username@IPADDRESS> replacing the username with the one you configured and the IP address of you Raspberry PI.
  6. You will be presented with a warning banner asking f you want to connect, type yes and hit enter.
  7. Enter the password you configured when setting up the Micro SD, and now you are connected to your Raspberry PI.
  
  
