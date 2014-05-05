What is OSInteraction?
----------------------
  Basically it is what it is called: "Operating System Interaction". When you write a program using OSI, it is automatically ported to all OS-es. It has similarities with SDL, but many nice features that SDL does not have.

This project is optimized for OpenGL games and applications.

OSi was built to be FAST, have a SIMPLE and easily READABLE CODE.

Everything is highly commented, so learning / understanding / copying from it, is very easy.


SOME features:
--------------
* When you write a program using OSi, the same code will run under Windows, Linux and Mac OSX, without changing any line of code. 
* One of the main features of OSi is to create any number of OpenGL windows, on any number of monitors. If the system has multiple graphics cards, all of them can be used in rendering. Each of these windows can be a full screen window, normal window or a window that spans on **all system monitors** (this last type of window uses only 1 graphics card to render with OpenGL - to use all graphics cards, 1 full screen window per monitor must be created). Today's games and applications do not use more than 1 graphics card usually and for sure will not work on all 3 big operating systems. Imagine a strategy game: on one monitor you have the map, on the other, building queues, factories, maybe a radar etc... don't know why so very few games use this kind of feature.
* Mouse/Keyboard/Joystick/ Gamepad (every kind) / GameWheel (all main HID's) support, for all OS-es, with almost all driver types (XInput, DirectInput, linux joystick.h method, etc)
* The Keyboard class was designed to be able to build Mortal-Kombat style games, if you wish - it has a history of the keys that were pressed and their time when they were pressed and depressed. It has support for text input and editing in unicode and many more things, about everything you need from a keyboard.
* OSdisplay class scans every monitor connected to the system, and stores it's capabilities - resolutions frequencies, etc. This data is easy to access, and is sorted and stored in the same manner under Windows/Linux/Mac.
* High performance timers for all OS-es (same function names, same variable outputs).
* OpenGL functions that have different usage mode/names under each OS, are nicely combined under 1 function. (ex: call glMakeCurrent(....), which knows to call wglMakeCurrent under WIN, glxMakeCurrent under LINUX, blaBlaBla under MAC)
* Tons of other nice stuff.

Usage highlights:
----------------
* osi.display.populate() -> it reads & holds every monitor data the computer has: 'populates' resolutions/frequencies, multi-monitor positions, everything. just 1 line!
* osi.createWindow(....) -> create an OpenGL window, in every possible way: windowed / fullscreen / fullscreen window/ or a window that spans on all monitors. You can create any number of windows, (1 per monitor, or multiple small windows if you want). You can use all graphics cards if you create a fullscreen window per monitor.
* osi.checkMsg() -> checks OS events, key inputs, gamepad movements, alt-tabs, everything, again, in just 1 line!
* Input class (global variable 'in') -> holds keyboard, mouse, joysticks, gamepads, gamewheels data/ data changes. It handles keyboard character input in unicode (should work on any keyboard on earth). Everything is updated using osi.checkMsg(), you just read what you need from it. It can be configured to update every HID manually (in a loop or something). EX: in.m.x holds mouse x coordonate ( 'in' is the Input class, 'm' is the mouse subclass, 'x' is a simple integer that holds the x coordonate value - i like things simple :) )



Licence: http://unlicense.org/ - so you can do whatever you want to do with this code - copy, change, wipe the floor, etc without any kind of pressure. Hope it helps!
