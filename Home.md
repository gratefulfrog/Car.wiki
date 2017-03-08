Welcome to the Car wiki!

# Status

Check it out! I can [drive like a blonde](https://youtu.be/xelwF6b5t9E)!

And I got [OSC over Serial](OSC over Serial) to work!  And created an Android app to control the speed and servo angle of an Arduino via Bluetooth carrying OSC over SLIP !!

See the [status page](status) for more details.

# ToDo
2. port processing code to Arduino/C++
4. Port or implement on Android (cf. [Processing Android Mode](http://android.processing.org/) and [Ketai Library](http://ketai.org/))  As well as my notes on the usage of those tools on my page [Android-Ketai page](https://github.com/gratefulfrog/Car/wiki/Processing-Android-mode-and-Ketai-Library).
1. Done: create comms protocol: Assign, Query,Execute
3. Done: implement [HC-06 Bluetooth coms](https://arduino-info.wikispaces.com/BlueTooth-HC05-HC06-Modules-How-To  ) 

# Issues
* need a good sensor to locate the car relative to the track edges; After extended discussion with SENSEI, it seems that a webcam is about all we have that will do it. Analysis consists of scanning UP the far left and right columns of pixel looking for the first non black pixel. That means we see the edge of the white line. Then we can use the same algos as in the CarSimM.

# Communications
Comms protocol, status, etc is described on the [comms page](Comms).

# Servo Control
I did some extensive work on encapsulating the servo functionalities in a set of classes.  The result is pretty good but there are some subtle issues regarding timing of sequential calls to set the servo angle.

I partially resolved this by implementing both millisecond and microsecond delta time calls for updating the servo when using angular velocity to control it as per the Minorsky PID implementation. 

This code is stable and is available [here](https://github.com/gratefulfrog/Car/tree/master/Arduino/Tests_and_Old/ServoTest_00). 
# Le Car
See the [Bob-Tesla page](BobTesla) for details.
