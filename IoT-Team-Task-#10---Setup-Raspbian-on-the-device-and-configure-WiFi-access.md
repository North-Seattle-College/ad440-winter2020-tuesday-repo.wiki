https://projects.raspberrypi.org/en/projects/raspberry-pi-setting-up

**What you will need:**<br/>
Raspberry Pi 3 (works for Zero, Zero W, 2 and 4)<br/>
Power supply<br/>
A microSD card<br/>
A keyboard and a mouse<br/>
A TV or computer screen<br/>
HDMI<br/>
An Ethernet cable<br/><br/>

**Set up your SD card:**<br/>
Download NOOBS<br/>
Format the SD card<br/>
Extract NOOBS from the zip archive<br/>
Copy the files<br/><br/>

**Connect your Raspberry Pi:**<br/>
Insert the SD card<br/>
Plug in Mouse and Keyboard<br/>
Plug in Screen<br/>
Plug in Power<br/><br/>

**Finish the setup:**<br/>
Follow the prompts to change password and set up WiFi and update system<br/><br/>

**Open SSH connection:**<br/>
Open Command Prompt<br/>
	-'sudo raspi-config'<br/>
	- select Interfacing Options<br/>
	= navigate to SSH<br/>
	- choose Yes<br/>
	- select OK<br/>
	- select Finish<br/><br/>

Unplug screen, mouse and keyboard and plug in Ethernet cable<br/>

Download Putty:<br/>
http://www.putty.org/<br/>
and install on computer<br/><br/>

Download Angry IP Scanner:<br/>
http://angryip.org/download/#windows<br/><br/>

Open Command Prompt<br/>
	-'ipconfig'<br/>
and note IPv4 address for Ethernet<br/><br/>

Open IP scanner and input ip range ###.###.###.1 through ###.###.###.255<br/>
find IP of your Raspberry Pi <br/><br/>

Open Putty and input Raspberry Pi address<br/>
login as: 'pi'<br/>
pi@{PI Address}'s password: 'password' or other password you set up
	

