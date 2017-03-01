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

# Working First Indirection Architecture from Android to Arduino!!
The Android CarProtocolTester app can now perform all the indirection actions available on the arduino class Indirectable!  Not only that, but it is much much cooler than before!
* get
* set
* addV
* minusV
* timesV
* divV

Updated Code: Now using a true Comms class, in Arduino/TestsAndOld/BTExperiments/Working2DirectionalCom/
* Arduino: [IndirectionTesterArduino_02](https://github.com/gratefulfrog/Car/tree/master/Arduino/Tests_and_Old/BTExperiments/Working2DirectionalCom/IndirectionTesterArduino_02)
* Android: [CarProtocolTester](https://github.com/gratefulfrog/Car/tree/master/Arduino/Tests_and_Old/BTExperiments/Working2DirectionalCom/CarProtocolTester)

## Issues:
* This indirection model is "too direct" because it provides direct access to the inidirectable variable, i.e. instance->set(var, val) with no room for checks on the set val. 
* We need a more indirect version in which instance->set(var, val) does not do the assignment directly, but instead calls instance->VarSetMethod(val).
* From the perspective of ownership & responsibility, it makes sense that the class owning the variable should know how to set it, and no the variable itself. This is because the class has many parameters that must be coherent, so the variable can only be modified in function of those parameters, which are unknown to the variable itself. In the current, too direct or too naive model, the underlying assumption is that the variable would know all that it needs to be able update itself. Clearly, not right...
* What to change:
  * previously instance creation was as per:  `Indirectable(float v);`
  * now we will do this:  `Indirectable( setFuncPtr, getFunPtr);` where we have a class SuperIndirectable and typedef's (syntax to be verified!)
    * `typedef float (SuperIndirectable::*setFuncPtr)(float);`
    * `typedef float (SuperIndirectable::*getFuncPtr)() const;`
  * So we need an abstract class SuperIndrectrble, then subclasses like SIAngle, SIAngularVelocity, SIPidParemeter, etc.
* 2017 03 01: to be implemented  
 