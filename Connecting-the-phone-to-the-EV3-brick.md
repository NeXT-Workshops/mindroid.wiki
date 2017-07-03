Follow this guide to connect the EV3 brick to an android phone. 

_Please note: Connecting the EV3 to the phone takes a few minutes. While it is easy to do once, it will be time consuming to do it more often. Therefore, we recommend to instruct the students to not unplug the USB cable during their workshop._
_See also: adb via Wifi._

## Getting started

First, make sure that you completed the following tasks:  
* Installing the _Robodancer_ app on the android phone  
* Installing the _ev3App_ on the brick

Open the _Robodancer_ app on the android phone. Turn the EV3 brick on. Connect the phone to the EV3 using a usb cable.
 
To establish a connection, _USB Tethering_ needs to be enabled on the phone. Either press _Activate Tethering_ in the _Robodancer_ app, or navigate to the phone's settings -> _More settings_ -> _Tethering and portable hotspot_ -> _enable USB Tethering_.  

## PAN USB settings

Select _PAN_ in the EV3’s start menu, then select _USB Client_ -> _Address_ -> _Automatic_. Make sure that all other settings besides the address are set to _Automatic_ as well.  
Navigate back to the start menu. The EV3 should restart its _PAN_ services and receive an ip address from the phone. When this process is successful, the ip address is displayed in the EV3’s start menu.  

## Choose default program
_Skip to the next step if you chose the default program previously._  
In the start menu, select _Programs_ -> _org.mindroid.ev3App.jar_.  
Navigate to _Set as default_.  
You can now start the _ev3App_ by selecting _Run Default_ in the EV3's start menu.

## Finalize the connection
Start the _ev3App_ on the brick. Please wait until the app displays _Waiting for connection_.  
In the _Robodancer_ app on the phone, press _Connect to Robot_. Then press _Initialize Configuration_.

