Just so everyone knows what's going on, the idea is to use a version of Lieven's car controlled with the software I developed for the simulator.

# There are a few sticky problems:

* How to communicate with the car while it is driving? This would be used for:
  * monitoring of car's control parameters,
  * live tuning of the parameters,
  * manual control,
  * emergency stop.

* What sensors to use?
  * The key information needed to navigate is to have be able to measure the distance to one of the white side-lines at 2 points approximately in line with the car's axles. I don't think that the precision is overly important.
  * I know that it would be easier to use a single sensor to measure the distance to the line, but that will not be enough to drive straight. My first simulation showed that very clearly (CarSimA).
  * After long discussion with SENSEI Yannick, it seems that the webcam is the only sensor in the parts list that has the approximate capability required.
  * A USB shield on the arduino will be required, or we'll have to use a Rpi.

* How to steer?
  * Single servo steering seems to be the way to go.
  * I would like to use a Savox SH-0262MG that I have in my spare parts.
  * I'll go with Lieven's implementation of go-cart rack steering for a first try, but I would prefer a simple pivoting axis.

* Is speed measurement necessary?
  * I'm not convinced that a genuine speedometer is required. The PWM value to the DC motor should be a good enough indicator of speed. I'm hoping that with some calibration we'll be able to judge the speed from the PWM value.

# So where am I now? (at home!!!)
* I've developed a [comms protocol](comms) that will allow remote control and monitoring of the car
* I've deployed that to an Android app that communicates via bluetooth to the Arduino.
* It's pretty solid, but I'm sorry to say, not quite perfect.
* I developed a BobServo architecture in [ServoTest_00](https://github.com/gratefulfrog/Car/tree/master/Arduino/Tests_and_Old/ServoTest_00)
* I did a lot of stuff, and found that No PID is fine so most of the previously developed stuff is of no use...
* current work: make a steerable car in the code:
  * `Car/Arduino/CarMA/CarMA.ino`
  * need to incorporate the time outs needed to control the servo into the servo class, and/or use micro second accumulation stepping

# What next?
* Port my car control software (CarSimA) to Arduino/C++
* Develop a monitoring and control app for Android
* develop the code to run the webcam as a sensor.

Yes, that's still quite a lot to do!
