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

The work around is to "add file" and add the library's .jar file to the sketch.  In Android mode, this is put in the 'Code' folder.

## Screen Issues
It seems that a call to `fullScreen()` is mandatory within `void setup()` 