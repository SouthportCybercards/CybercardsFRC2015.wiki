# Links

RoboRio technical specs: https://decibel.ni.com/content/docs/DOC-30419

http://www.team358.org/files/programming/ControlSystem2015-2019/

[KH Engineering RoboRio FAQ][KH Engineering RoboRio FAQ]

http://khengineering.github.io/RoboRio/faq/roborio/

https://decibel.ni.com/content/docs/DOC-34731

# Setting up the Development Environment
* Install CD that came with FRC robotics kit. Insert in drive and install all packages.
* Be sure to follow product activation instructions
* Install eclipse following directions:
 * http://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java
 * Skip the steps pertaining to java environment
 * Be sure to install plugins at the bottom of the instructions:
  * Option 1: Online Install is the recommended method
  * Exclude the "Robot Java Development portion
 * Install the NI update by following the link at bottom of page. Quoted below:
  * "Installing the FRC 2015 Update Suite (All Languages)"
  * It will direct to site below to download update suite:
  * http://www.ni.com/download/first-robotics-software-2015/5112/en/

# Flashing a new firmware image:
* Imaging tool is under "C:\Program Files (x86)\National Instruments\LabVIEW 2014\project\roboRIO Tool\roboRIO_ImagingTool"

# Setting up RioLog output to screen for debug:

#Building and Deploying Software
* Right click the build.xml file in the project
 * Click "Run As"
 * Select the "Ant Build" option
 * This will build the software, attempt to connect to the RoboRio and deploy the software.

# IP Address:
> More detail can be found here: [KH Engineering RoboRio FAQ]
* Via USB: 172.22.11.2

# Troubleshooting:
* If the roboRIO does not have communications CHECK THE IPv4 settings
 * Go to "Control Panel"
 * Go to "Network and Internet"
 * Go to "Network Connections"
 * Right click "Local Area Connection"
 * Select "Internet Protocol Version 4 (TCP/IPv4)"
 * Select "Properties"
 * Ensure they are set to "Obtain an IP address automatically" and "Obtain DNS server address automatically"

[KH Engineering RoboRio FAQ]:http://khengineering.github.io/RoboRio/faq/roborio/