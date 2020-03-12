### Build Ubuntu Linux Host with VMWare

Note: I found the documentation on the Texas Instruments site to be the best way to get this working on my machine. It is no longer maintained and some it is outdated, but I found it to still work. They used Windows 7, but my Windows 10 worked just fine. However, they used Ubuntu 14, and mine did not work running later versions such as 15 and 16. I would highly recommend using Ubuntu 14. Also, they suggest only 40 GB, but I found when trying to download Code Composer Studio, it would crash the machine due to lack of space. I would suggest putting at least 50-60 GB. 
The documentation on the Texas Instruments site can be found here: 
http://software-dl.ti.com/processor-sdk-linux/esd/docs/latest/linux/How_to_Guides/Host/How_to_Build_a_Ubuntu_Linux_host_under_VMware.html

1. Download ISO image for Ubuntu 14.04 from this site:
 http://releases.ubuntu.com/14.04/

2.Download and install VMWare from this site:
http://www.vmware.com

* Login to the vmware website
* Select VMware Player from the products menu
* Follow the steps to download VMware Player(this name is slightly different in the new version of VMWare an does not match the TI docs - but the closest anme to VMWare Player is the one you want to install)

* Start VMware.
* From the File menu select “Create a New Virtual Machine...”
* Choose to install the operating system later.  Click “Next”.
* Select Linux as the “Guest Operating System” and then choose Ubuntu as the “Version”.  Click “next”.
* Provide a “Virtual machine name” and “Location” where the machine will be stored on the Windows host.  The defaults are fine here. Click “Next”.
* Click “Finish” to complete the creation of the virtual machine.

Once you get here, the TI documentation will have you go in and change some setting of the VM - I did this and it made it worse. I would suggest leaving the machine alone and starting it up. Same for adding a serial port - I did not find this helpful, and it just wasted time. Also, it will tell you to install VMWare Tools - this will already be done. I believe it is because the documentation is out-of-date. 

If you would like to test your network connection, go to your terminal, and type "ifconfig" - everything should be working normally. This should return information about the network connection.  Under eth0 the IP address should be similar (but not the same) as the IP address owned by the Windows host.

### Reading the SD Card

You will have to use an USB card reader to use the SD card. It will not read it properly otherwise. Once it is inserted You will see a poop-up asking which machine you like to use - select your virtual machine.

You will immediately see the contents of the SD card including the "START HERE" file. 

### Downloading Code Composer Studio
Link to download CCS: http://www.ti.com/tool/download/CCSTUDIO
This was slightly different than downloading on the regular host PC. Obviously you will want to select Linux version instead of your usual operating system. As I said, I had difficulty getting it to download as it would keep crashing my machine. Peter had some more luck and his got farther. Although he hit a point where it said there are missing some dependencies. I was able to find this page in the TI documentation for this problem:

https://processors.wiki.ti.com/index.php/Linux_Host_Support_CCSv7

This never did solve the problem, but you may find it helpful. I am wondering it is because the documentation is simply out-of-date, or if we were doing something wrong.


### Ubuntu Set Up to Network Boot AM335x 
I was not able to do this successfully, and ran out of time to keep trying. But I am putting this here for your information in case you are able to get this far. Here is the link to the TI documentation:

http://software-dl.ti.com/processor-sdk-linux/esd/docs/latest/linux/How_to_Guides/Host/How_to_Setup_Ubuntu_1404_Network_Boot.html

My very first problem was that the "xinetd" dependency did not install. I searched and it seems to be a pretty standard linux dependency, and short of using "apt-get update" or "apt-get upgrade" there was no other advice to fix this. Neither of those worked for me. 
