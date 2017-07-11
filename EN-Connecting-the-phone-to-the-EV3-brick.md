Follow this guide to connect the EV3 brick to an android phone. 

_Please note: Connecting the EV3 to the phone takes a few minutes. While it is easy to do once, it will be time consuming to do it more often. Therefore, we recommend to instruct the students to not unplug the USB cable during their workshop._
_See also: adb via Wifi._

## Getting started

First, make sure that you completed the following tasks:  
* Installing the _Robodancer_ app on the android phone  
* [Installing the _ev3App_ on the brick](Installing-the-ev3App-on-the-brick)

Open the _Robodancer_ app on the android phone. Turn the EV3 brick on. Connect the phone to the EV3 using a usb cable.
 
To establish a connection, `USB Tethering` needs to be enabled on the phone. Either press `Activate Tethering` in the _Robodancer_ app, or navigate to the phone's settings -> `More settings` -> `Tethering and portable hotspot` -> `enable USB Tethering`.  

## PAN USB settings

Select `PAN` in the EV3’s start menu, then select `USB Client` -> `Address` -> `Automatic`. Make sure that all other settings besides the address are set to `Automatic` as well.  
Navigate back to the start menu. The EV3 should restart its `PAN` services and receive an ip address from the phone. When this process is successful, the ip address is displayed in the EV3’s start menu.  
In the _Robodancer_ app on the smartphone, open the `Settings` and input the EV3's ip address.

## Choose default program
_Skip to the next step if you chose the default program previously._  
In the start menu, select `Programs` -> `org.mindroid.ev3App.jar`.  
Navigate to `Set as default`.  
You can now start the _ev3App_ by selecting `Run Default` in the EV3's start menu.

## Finalize the connection
Start the _ev3App_ on the brick. Please wait until the app displays "Waiting for connection".  
In the _Robodancer_ app on the phone, press `Connect to Robot`. Then press `Initialize Configuration`.