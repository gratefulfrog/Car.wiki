Welcome to the Car wiki!

# ToDo
1. create comms protocol: Assign, Query,Execute
2. port processing code to Arduiono/C++
3. implement [HC-06 Bluetooth coms](https://arduino-info.wikispaces.com/BlueTooth-HC05-HC06-Modules-How-To  ) 
4. Port or implement on Android (cf. [Processing Android Mode](http://android.processing.org/) and [Ketai Library](http://ketai.org/))  As well as my notes on the usage of those tools on my page [Android-Ketai page](https://github.com/gratefulfrog/Car/wiki/Processing-Android-mode-and-Ketai-Library).

# Issues
* need a good sensor to locate the car relative to the track edges

# Comms Protocol
## Command post to Car
I am thinking of sending 8 byte messages of the form: `cddnnnnn`
When sent from command post to the car:
* `c` : is one of s | g | x  meaning set | get | execute
* `dd` : is two characters representing digits [0..9] these digits would be the index of the variable being set or get, or the ID of the command to execute
* `nnnnn` : are 5 characters representing a floating point number which may or may not include a single decimal point. This floating point would be the value to be set, or maybe an argument to the command to execute.

## Car to Command post
When the car sends to the command post, a 9 byte message of the form `bcddnnnnn`
* `b` is one of G | E meaning Good or Error,
* `c` : is one of s | g | x  meaning set | get | execute
* `dd` : is two characters representing digits [0..9] these digits would be the index of the variable being set or get, or the ID of the command to execute
* `nnnnn` : are 5 characters representing a floating point number which may or may not include a single decimal point. This floating point would be the current value of the variable, or maybe the value returned buy the command executed.

Fo this to work we need a clever way of indirectly getting and setting instance member variables. I would use my general indirectable class, currently being tested. 

# Getting BT to work!
Today, I can send from the Nexus 4 via bluetooth to the Linvor2 on SoftwareSerial (pins 2,3). The data is
received and interpreted with no problem.

However, I cannot see how to reply, yet.

Code: Arduino/TestsAndOld/BTExperiments/
* Arduiono:  BT_Display_incoming_arduino
* Nexus: Test_15_BT_Cursor_send (from Test_15 which does send and recieve over BT using OSC messages)

# Working bidirectional Bluetooth coms!
This code can reliably connect, and reconnect if connection lost. It seems like I managed to somehow get around all the quirks in Ketai. What a shame that it isn't better....

Code: Arduino/TestsAndOld/BTExperiments/Working2DirectionalCom/
* Arduiono:  CarComTesterEchoLed:  just reads from Serial and echos back at 115200, if the incoming[1] == '1' turns on led, otherwise turns it off
* Android: CarProtocolTester a little gui sends 8 characters and reads what it gets back, doesn't check all errors but vibrates if it finds one.

# Working Indirection from Android to Arduino!!
The Android CarProtocolTester app can now perform all the indirection actions available on the arduino class Indirectable!  Not only that, but it is much much cooler than before!
* get
* set
* addV
* minusV
* timesV
* divV

Code: Arduino/TestsAndOld/BTExperiments/Working2DirectionalCom/
* Arduino: IndirectionTesterArduino
* Android: CarProtocolTester

 