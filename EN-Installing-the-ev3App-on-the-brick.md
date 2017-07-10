If you have not imported the projects yet click [here](https://github.com/Echtzeitsysteme/mindroid#how-to-import-the-projects).

## LeJOS
[Download](https://sourceforge.net/projects/ev3.lejos.p/files/) and extract LeJOS in `zip` format on your computer. Export the location in which you installed the libraries as an environment variable `EV3_HOME`.

## Setup EV3 as Access Point
Connect the EV3 brick to your computer.
Select `PAN` in the EV3’s start menu, then select `Access Pt` -> `Address` -> `Advanced`.  
Set the ip address to `10.0.1.1`.  
Make sure that all other settings besides the address are set to `Automatic`.  
Navigate back to the start menu. The EV3 should restart its `PAN` services and display the ip address in its start menu afterwards.  

## Gradle Deployment
Open the _ev3App_ project in IntelliJ. View the Gradle Tool Window (`View`-> `Tool Windows` -> `Gradle`).  
Find the task `deployEV3`. It belongs to the ev3App and should be located in `Tasks/other`.  
Right-click the task to run it.