###Overview
 This is the main class that holds everything together. It handles operating system events/messages, utility functions and creates the OpenGL windows. 

###[Class members and functions](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions)

###Usage

First, chekck out [Getting Started example](https://github.com/alec101/OSInteraction/wiki/Getting-started)

So the basic structure of a program that uses osinteraction is:

1. include the header file `#include "osinteraction"`
2. create a window with `osi.createGLwindow(..)`
3. initialize the input class - `in.init()`
4. in the main program loop check system messages/events with `osi.checkMSG()`
5. update input class - `in.update()` this updates mouse/keyboard/rest of HIDs that are active, meaning that it will read from different drivers etc to update all the osiInput class members/member classes

###Things you can/should do before creating any window:

* You can check [`osi.settings.renderer` and `osi.settings.pixelFormat`](https://github.com/alec101/OSInteraction/wiki/osi::settings) for specific OpenGL renderer and pixel format parameters. So basically any change you want to do, you change in `osi.settings` then any call to `osi.createGLwindow()` will use the changed settings.

* A program icon can be set before any window is created, with [`osi.setProgramIcon(fileName)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#void-osisetprogramiconconst-char-file).

* Create a splash window for your program/game with `osi.createSplashWindow(fileName)`. After you no longer need this window, you can destroy it with osiWindow::delData();

* Check [`osi.path`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#str8-osipath), [`osi.argc`, `osi.argv[]`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#int-osiargc-and-char-osiargv), [`osi.cmdLine`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#str8-osicmdline) for program line arguments. `argc` and `argv[]` are the same as the main() func's arguments, but due to the fact that in windows main turns into WinMain(with OtherArguments), osi handles them instead.

###Things you can/should do after `in.init()` is called:

* Check out what gamepads/joysticks are plugged in. If `in.gp[0].mode` is not 0, there's a gamepad present in slot0, and you can activate it with `in.gp[0].activate()`, signaling the osiInput class to update it's internal values. Check out more on [gamepads](https://github.com/alec101/OSInteraction/wiki/Input::Gamepad-class)/[joysticks](https://github.com/alec101/OSInteraction/wiki/Input::Joystick-class)/gamewheels.

###Things to know/do in the main program loop

* `osi.checkMSG()` should be the first func in the loop. It updates `osi.present` variable, that is used by osi internally, and handles all the system messages/events.
* `in.update()` updates the mouse and all the HIDs that were activated (gamepads/joysticks must be manually activated)
* Check [`osi.flags`](https://github.com/alec101/OSInteraction/wiki/osi::flags-struct) flag structure, for important program flags that were raised by `osi.checkMSG()` and `in.update()`. Ex: the system can signal the program to close and in that case, `osi.flags.exit` flag is raised (set to true).








