Welcome to the OSInteraction wiki!

It uses some classes from https://github.com/alec101/-utilClasses
-----------------------------------------------------------------

###[What is OSInteraction?]

###[Getting Started](https://github.com/alec101/OSInteraction/wiki/Getting-started)


What is OSInteraction:
----------------------
  It is some kind of wrapper? Basically it is what it is called: "Operating System Interaction". When you write a program using OSI, it is automatically ported to all OS-es. It has similarities with SDL, but many nice features that SDL does not have.

This project is optimized for OpenGL games and applications.

SPEED / SIMPLICITY / SMALL SIZE were/are the main driving forces used in creating this project.

Everything is highly commented, so learning / understanding / copying from it, is very easy.


SOME features:
--------------
* Use the same code for all 3 big OS-es, WIN/MAC/LINUX (looking forward to PS4/XBOX)
* Create an OpenGL window, with the same function call, on all operating systems. This window can be full screen, full screen window or span on MULTIPLE MONITORS (or a simple window, ofc)
* Create as many windows as you wish on ANY NUMBER OF MONITORS. If the user has multiple graphics cards, creating a window on each monitor, makes possible to use all cards to draw with OpenGL (spanning a window on multiple monitors only uses 1 graphics card, i found, in my research). Imagine a strategy game: on one monitor you have the map, on the other, building queues, factories, maybe a radar etc... don't know why so very few games use this kind of feature.
* Joystick/ Gamepad (every kind) / GameWheel support, for all OS-es, with almost all driver types (XInput, DirectInput, linux joystick.h method, etc)
* Keyboard class: should work ( :) ) on all keyboards in the world; key press history with time @ press& release (this was designed so it is possible to make a Mortal Kombat style game); a buffer for typed characters & many more things (usually everything you need from a keyboard)
* Mouse: multiple ways to update internal variables - OS events (default) usually the best way, it has the most features - or just call an update() function (some features just need to be taken from OS events tho); ofc, has many useful variables (time @ last button release&press, etc)
* OSDisplay: it reads every monitor data: you have the number of monitors, every resolution size that each monitor supports, each frequency, etc. Data is very easy to access, ofc
* High performance timers for all OS-es (same function names, same variable outputs).
* OpenGL functions that have different usage mode/names under each OS, are nicely combined under 1 function. (ex: call glMakeCurrent(....), wich knows to call wglMakeCurrent under WIN, glxMakeCurrent under LINUX, blaBlaBla under MAC)
* Tons of other nice stuff. If this project will become popular the wiki might be expanded with more exact documentation.


Usage highlights:
----------------
* osi.display.populate() -> it reads & holds every monitor data the computer has: 'populates' resolutions/frequencies, multi-monitor positions, everything. just 1 line!
* osi.createWindow(....) -> create an OpenGL window, in every possible way: windowed / fullscreen / fullscreen window/ or a window that spans on all monitors. You can create any number of windows, (1 per monitor, or multiple small windows if you want). You can use all graphics cards if you create a fullscreen window per monitor.
* osi.checkMsg() -> checks OS events, key inputs, gamepad movements, alt-tabs, everything, again, in just 1 line!
* Input class (global variable 'in') -> holds keyboard, mouse, joysticks, gamepads, gamewheels data/ data changes. It handles keyboard character input in unicode (should work on any keyboard on earth). Everything is updated using osi.checkMsg(), you just read what you need from it. It can be configured to update every HID manually (in a loop or something). EX: in.m.x holds mouse x coordonate ( 'in' is the Input class, 'm' is the mouse subclass, 'x' is a simple integer that holds the x coordonate value - i like things simple :) )



Licence: http://unlicense.org/ - so if you have the urge to wipe the floor with this code, you can legally do it!



