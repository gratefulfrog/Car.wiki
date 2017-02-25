Welcome to the Car wiki!

# ToDo
2. port processing code to Arduino/C++
4. Port or implement on Android (cf. [Processing Android Mode](http://android.processing.org/) and [Ketai Library](http://ketai.org/))  As well as my notes on the usage of those tools on my page [Android-Ketai page](https://github.com/gratefulfrog/Car/wiki/Processing-Android-mode-and-Ketai-Library).
1. Done: create comms protocol: Assign, Query,Execute
3. Done: implement [HC-06 Bluetooth coms](https://arduino-info.wikispaces.com/BlueTooth-HC05-HC06-Modules-How-To  ) 

# Issues
* need a good sensor to locate the car relative to the track edges; After extended discussion with SENSEI, it seems that a webcam is about all we have that will do it. Analysis consists of scanning UP the far left and right columns of pixel looking for the first non black pixel. That means we see the edge of the white line. Then we can use the same algos as in the CarSimM.

# Communications
Comms protocol, status, etc is described on the [comms page](https://github.com/gratefulfrog/Car/wiki/Comms).

# The Bob-Tesla
## Steering
Steering will be done with a single high speed [Savox SH-0262MG digital servo](http://www.savoxusa.com/Savox_SH0262MG_Micro_Digital_Servo_p/savsh0262mg.htm)  Some interesting values from the reference page:
* speed(@4.8V sec/60): .08
* Speed(@6.0V sec/60): .06
* Running current (at no load): 60 mA @ 4.8V
* Running current (at no load): 80 mA @ 6.0V
* Stall current (at locked): 480 mA @ 4.8V
* Stall current (at locked): 600 mA @ 6.0V
* Idle current (at stopped): 5 mA @ 4.8V
* Idle current (at stopped): 5 mA @ 6.0V
* Limit angle: 220°±10°
* Control system: Pulse width modification
* Amplifier type: Digital Controller
* Operating Travel: 90° (when1000→2000 μsec)
* Neutral position: 1500 μsec
* Dead band width: 5 μsec
* Rotating direction: Clockwise (when1500→2000 μsec)
* Pulse width range: 700→2300 μsec
* Maximum travel: Approx 150°(when700→2300 μsec)