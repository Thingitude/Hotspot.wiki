# Hotspot build instructions

Get your Pi up and running and configure the wifi dongle so it connects to the network.  Call your Pi hotspotn where n is the next number. Set the timezone, keyboard etc and change the password to 2Hot2handle
When you’ve got it working upgrade the operating system.  Open up a command line window:  
`sudo apt-get update`  
`sudo apt-get dist-upgrade`  
This takes FOREVER, so find something else to do.  When it’s done, reboot the Pi.  Using your laptop’s Teraterm software, open a SSH window to your device (which you named hotspotn) and then login to get a command line terminal up.  
It’s time to install the various packages we need:

`sudo apt-get install aircrack-ng`  
`sudo apt-get install i2c-tools`  
`sudo apt-get install mosquitto`  
`sudo apt-get install mosquitto-clients`  
`sudo apt-get install pciutils`  
`sudo apt-get install tshark`  
`sudo apt-get install wiringPi`  

So far so good, next we need to enable I2C so that we can read the sensors.  

`sudo raspi-config `
...select Advanced options -> I2C config and enable I2C
Now that everything is ready we can install the hotspot code.  
Now navigate to /home/pi with the cd command and then type the following command:

`git clone https://github.com/Thingitude/Hotspot.git`

and then follow the instructions on screen (You will need a github account for this)
Once it has copied across:  

`sudo vi /etc/rc.local` 
...and add the following 2 lines at the start (after the comments):

`#Autorun the Reading Hotspot monitor script`  
`sudo /home/pi/Hotspot/HotspotMonitor.sh 2>/var/log/hotspot.log &`  

Ok, now we need to give the Pi a static IP address.  We are using 169.254.74.1n where n is your hotspot number.  The static IP address is important because you'll want to connect to it from your laptop.  

`sudo vi /boot/cmdline.txt`  
and add " ip=169.254.74.1n" where n is your hotspot number, to the end of the line (don't include the quotes).

That’s it!  Turn it all off, plug in the radio and sensor boards and turn it on again.  Ta da!

## RTC (Real Time Clock) setup instructions  
https://elementztechblog.wordpress.com/2015/08/08/real-time-clock-rtc-interfacing-with-raspberrypi/
