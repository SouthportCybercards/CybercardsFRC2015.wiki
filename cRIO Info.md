# cRIO Information

This page outlines instructions and information related to the National Instruments cRIO.

## Links

## Instructions

### Programming a new robot:
* Flash the cRIO - can be found at */national instruments/labview2013/project/CRIO Tool/FRC CRIO Imaging Tool*
* This is used to flash and configure the CRIO
* Turn on the cRIO 
* Plug in correct Ethernet cable 
* Set Ethernet ip address to a static ip
  - Go to network connection settings 
  - Use a specified ip 
  - Make it is on the same sub-net 
    -First three (ip) digits are the same 
      // ping to confirm connection (CMD)
  - Check for friendly green light on the left side of ethernet port (cRIO side)
* Flash the firmware of the cRIO 
    - start button
    - all programs 
    - National Instruments 
    - Labview 2013
    - FRC CRIO Imaging Tool 2014 
* In program use Windriver C++ tool 
      - press apply in developer environment 

### cRIO Networking
Current CRIO ip - 10.15.29.2


###Rebooting the CRIO:
* From the driver station
    * Diagnostics -> reboot
* From the netconsole
    * Tbd
* On the robot
    * Just power it off and on.


Drivers station:
C:/program files (x86)/frc driver station/driver station.exe
There is a link on the desktop
