I come back to the Ketai library after 3 years of absence and see that it is still not well documented.  The so-called documentation, the e-book Rapid Android Development is hardly up to date and the example code mostly does not run as it is presented.

# Reference links:
* [Keati Page](http://ketai.org/)
* [Android Mode for Processing](http://android.processing.org/)
* [Rapid Android Devt.](https://pragprog.com/book/dsproc/rapid-android-development): lots of stuff out of date, or simply wrong, but still useful as an overview/introduction. If only the code worked better...

# How to get it to work!
## Using the emulator
First create an emulator , using the Android AVD Manager: Mine is Android 6.0 platform, API level 23, CPU: Intel Atom x86_64.

Then, start it up. Wait for it to be fully up and running!

Then, use the menu `Sketch/Run in Emulator`.

## Library Problems
It seems that in processing 3.3 there is an issue with the library manager that means that contributed libraries don't show up as installed, even though they are physically present in the sketchbook/libraries folder.

The issue is that the ketai installer creates a folder with the name `Ketai` , i.e. leading uppercase, but installs a jar file named `ketai.jar`, all lowercase. Processing cannot cope with this difference, on Linux at least.

The solution is to change the name of the folder in which `ketai` is installed to EXACTLY match the name of the `ketai.jar` file. In my case, I change the name of the folder to `ketai` (all lowercase) which matches the jar file name work around is to "add file" and add the library's .jar file to the sketch.  In Android mode, this is put in the 'Code' folder.

## Screen Issues
It seems that a call to `fullScreen()` is mandatory and that calls to `orientation`  can somehow cause a crash.

The solution is to extract all those calls from within `void setup()` and mut them in the definition of `void settings()` as per

```
public void settings(){
  fullScreen();  // must be the first call
  orientation(LANDSCAPE);  // orientation(PORTRAIT)
}
void setup(){
  // other stuff here
}
``` 

# Working code
I have been working through most of the examples in `Rapid Android Development` by Daniel Sauter.  My working code (for Nexus 4) can be found in this repo: https://github.com/gratefulfrog/ProcessingAndroidMode

## Basics
* all good!

## Touch Screen
* all good!

## Sensors
* all good!

## Location
* mostly worked,
* didn't get bearing to work, but didn't try very hard...

## Cameras
* basic usage seems ok,
* but switching cameras or other stuff seems to cause x,y width, height problems.. may be a Ketai issue?

## Peer to Peer Networking and Bluetooth
### Wifi
* WiFi client/server example works fine if the wifi network allows you to open ports! (Test_12_Wifi*)
* Wifi shared whiteboard: works perfectly (Test_13_Wifi_Shared_Whiteboard)
* Wifi shared balance-board (Test_14_Wifi_BalanceBoard): sort of works, but could only partially communicate between the Yezz and the Nexus. I did not explore why. 

### Bluetooth
* Test_15_BT_Cursors_00 : works perfectly: To be noted 
  * The function  `bt.getConnectedDeviceNames()`  
    returns an `ArrayList of Strings` of the form `Toto(aa:bb:cc:dd:ee:ff)`  
    To extract the name and address of each device:
```
  for (String device: devices){
    String name     = split(device, '(')[0];
    String address  = split(split(device, '(')[1],')')[0];
```

## Outstanding failures
* The `Significant Motion` sensor seems to be broken - or maybe my motions are simply insignificant ?
* using the `KetaiCamera` there seems to be some issue of width, height parameters not working right and causing the whole thing to crash.  The basic app works, but that's all.