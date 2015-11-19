# Compilation and Downloading Software Instructions
This wiki page contains information related to building and downloading software builds to the robot.

## 2015+ (roboRIO)
* Connect the roboRIO to the laptop via usb tether.
* In eclipse,right click build.xml, choose Run As > Ant Build
* The build is a two step (automatic) process. First, it will compile the code, (stuff will run through the console pretty fast.) Then the console screen will clear and it will upload it to the RIO, and will say at the end that it was successful and the time it took, typically about 30 seconds. 

## 2015+ Links
[WPI build/download info: use ant build instead of wpi deploy.](http://wpilib.screenstepslive.com/s/4485/m/13810/l/145320-building-and-downloading-a-robot-project-to-the-roborio)

## Old Links
[WPI First Robotics Resource Page](http://first.wpi.edu/FRC/frccupdates.html)

[FRC Getting Started Guide](http://wpilib.screenstepslive.com/s/3120)

[C++ Tool Installation](http://wpilib.screenstepslive.com/s/3120/m/7913/l/79732-installing-the-c-development-tools)

[WPILib Doxygen Documentation](http://www.virtualroadside.com/WPILib/index.html)

[FRC Technical Resources](http://www.usfirst.org/roboticsprograms/frc/technical-resources)

[FRC Software Resources](http://www.usfirst.org/roboticsprograms/frc/softwareresources)

[Getting Started with C++](http://wpilib.screenstepslive.com/s/3120/m/7913)

[WPILib C++ Wiki](http://wpilib.screenstepslive.com/s/4485/m/13810)

[Chief Delphi C++ Forums](http://www.chiefdelphi.com/forums/forumdisplay.php?f=183)

## Instructions

### Building a project 
* Right click on the project 
    * Build options -> Clean Project 
    * Build Project 

### Programming a robot 
* To set the file to be downloaded to the robot 
    *  In wind river, set the file to be downloaded Window -> Preferences -> FIRST downloader 
    *  Point to the file to be downloaded 
* From in wind river workbench
    * Undeploy 
    * Redeploy 
* Power cycle the robot