##If the driver station will not connect (2015)
*Ensure connections are good on robot (router power, ethernet between router and RIO, etc.)
*Start>cmd>ping roboRIO-1529.local
*If ping succeeds
*check that team number in driver station is 1529 NOT xxyy
*If ping fails
*http://wpilib.screenstepslive.com/s/4485/m/24193/l/284355-roborio-network-troubleshooting

## Setting the router for 'In School WiFi'
*power on router
*Connect to pc via ethernet cable (lan)
*open FRC Bridge Config Utility (C:/Program Files (x86)/FRC Bridge Configuration Utility/FRC Bridge Configuration Utility.exe
*Click yes on the UAC box
*Set to "Local Area Connection", click ok
*set team number to 1529
*no password
*set radio model (revA or revB) and mode (usu. 2.4 ghz)
*Click configure


##(OLD)To set the router to 'in school wifi' mode:
* Reset the router
* Connect the router to the ethernet port of the computer
* Use the FRC Bridge Configuration Utility
    * This can be found at C:\Program Files (x86)\National Instruments\LabVIEW 2013\project\FRC Bridge Tool
    * Select 'Local Ethernet Connection', Click 'Next'
    * Enter the team number (ie, 1529) and set the password to something (ex. cybercards)
    * Click 'OK'
    * When it is completed, the computer will be given an appopriate IP and the router will be set up for wireless use.
* If it doesn't work, make sure the router was properly reset and that the ethernet cord is correctly plugged in and try again.
