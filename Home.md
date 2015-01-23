Welcome to the OSInteraction wiki!



***

###[What is OSInteraction?](https://github.com/alec101/OSInteraction/wiki/What-Is-OSInteraction-&-Features)

###[Getting Started](https://github.com/alec101/OSInteraction/wiki/Getting-started)

#Class list:

## OSInteraction
 
###Overview

The 'core' of this project. General functions, OpenGL functions that have OS specific names/parameters, high performance timers, important program flags, etc.

###Members
* [settings](https://github.com/alec101/OSInteraction/wiki/osi::settings)
* [path](https://github.com/alec101/OSInteraction/wiki/osi::cmdLine,-argc,-**argv,-path)
* [cmdLine](https://github.com/alec101/OSInteraction/wiki/osi::cmdLine,-argc,-**argv,-path)
* [argc, **argv](https://github.com/alec101/OSInteraction/wiki/osi::cmdLine,-argc,-**argv,-path)
* [osiDisplay display](https://github.com/alec101/OSInteraction/wiki/OSinteraction::OSIDisplay-osi.display-subclass)
* [osiWindow win[]](https://github.com/alec101/OSInteraction/wiki/OSinteraction::win%5B%5D)
* [primWin](https://github.com/alec101/OSInteraction/wiki/OSinteraction::win%5B%5D)
* [present](https://github.com/alec101/OSInteraction/wiki/OSInteraction::present-&-OSInteraction::eventTime)
* [eventTime](https://github.com/alec101/OSInteraction/wiki/OSInteraction::present-&-OSInteraction::eventTime)
* [flags struct](https://github.com/alec101/OSInteraction/wiki/OSInteraction::flags-struct)
* [glRenderers, *glr](https://github.com/alec101/OSInteraction/wiki/osiRenderer-and-renderer-related)

###Member functions
* [checkMSG()](https://github.com/alec101/OSInteraction/wiki/OSInteraction-member-functions-1)
* [startThread()](https://github.com/alec101/OSInteraction/wiki/OSInteraction-member-functions-1)
* [createGLWindow()](https://github.com/alec101/OSInteraction/wiki/OSInteraction-member-functions-2)
* [killGLWindow()](https://github.com/alec101/OSInteraction/wiki/OSInteraction-member-functions-2)
* [primaryGLWindow()](https://github.com/alec101/OSInteraction/wiki/OSInteraction-member-functions-2)
* [primaryGLWindow()](https://github.com/alec101/OSInteraction/wiki/OSInteraction-member-functions-2)
* [killPrimaryGLWindow()](https://github.com/alec101/OSInteraction/wiki/OSInteraction-member-functions-2)
* [setProgramIcon()](https://github.com/alec101/OSInteraction/wiki/OSInteraction-member-functions-1)
* [createSplashWindow()]()
* [getNanosecs()](https://github.com/alec101/OSInteraction/wiki/OSInteraction-member-functions-1)
* [getMicrosecs()](https://github.com/alec101/OSInteraction/wiki/OSInteraction-member-functions-1)
* [getMillisecs()](https://github.com/alec101/OSInteraction/wiki/OSInteraction-member-functions-1)
* [getClocks(uint64 *out) WIP - might get wiped
* [clocks2nanosecs(uint64 *out) WIP - might get wiped
* [clocks2microsecs(uint64 *out) WIP
* [clocks2millisecs(uint64 *out) WIP
* [exit()](https://github.com/alec101/OSInteraction/wiki/OSInteraction-member-functions-1)
* [void swapBuffers(OSIWindow *w)](https://github.com/alec101/OSInteraction/wiki/void-OSInteraction::swapBuffers(OSIWindow-*w))
* [void swapPrimaryBuffers()](https://github.com/alec101/OSInteraction/wiki/void-OSInteraction::swapBuffers(OSIWindow-*w))
* [bool glMakeCurrent(OSIWindow *w)](https://github.com/alec101/OSInteraction/wiki/OSInteraction::glMakeCurrent(OSIWindow-*w))
* bool glCreateRenderer(OSIWindow *w) WIP
* bool glDestroyRenderer(OSIWindow *w) WIP
* [osiRenderer *assignRenderer(osiWindow *w)](https://github.com/alec101/OSInteraction/wiki/osiRenderer-and-renderer-related)
* [osiRenderer *createRendererMon(osiMonitor *m)](https://github.com/alec101/OSInteraction/wiki/osiRenderer-and-renderer-related)
* [osiRenderer *createRendererWin(osiWindow *w)](https://github.com/alec101/OSInteraction/wiki/osiRenderer-and-renderer-related)
* [void delRenderer(osiRenderer *)](https://github.com/alec101/OSInteraction/wiki/osiRenderer-and-renderer-related)

-
-
## osiDisplay

###Overview
It handles everything about monitors - number of monitors, resolutions each monitor supports, frequencies, position on the 'virtual desktop' and functions to change monitor resolution.

###Members
* [short nrMonitors](https://github.com/alec101/OSInteraction/wiki/OSinteraction::OSIDisplay-osi.display-subclass)
* short nrCards WIP
* [short vx0, vy0, vdx, vdy](https://github.com/alec101/OSInteraction/wiki/OSinteraction::OSIDisplay-osi.display-subclass)
* [osiMonitor *monitor](https://github.com/alec101/OSInteraction/wiki/OSIMonitor-struct)
* [osiMonitor *primary](https://github.com/alec101/OSInteraction/wiki/OSinteraction::OSIDisplay-osi.display-subclass)
* chainList renderer WIP
* Renderer rData WIP

###Member functions
* [void populate(OSInteraction *t)](https://github.com/alec101/OSInteraction/wiki/OSIDisplay::populate())
* [bool changeRes(OSIWindow *w, OSIMonitor *m, short dx, short dy, int8 bpp, short freq= 0)](https://github.com/alec101/OSInteraction/wiki/OSIDisplay::changeRes(..)-Resolution-change-functions)
* [void restoreRes(OSIWindow *w, OSIMonitor *m)](https://github.com/alec101/OSInteraction/wiki/OSDisplay::changeRes(..)-Resolution-change-functions)
* [void restoreAllRes()](https://github.com/alec101/OSInteraction/wiki/OSDisplay::changeRes(..)-Resolution-change-functions)
* [bool changePrimary(short dx, short dy, int8 bpp, short freq= 0)](https://github.com/alec101/OSInteraction/wiki/OSDisplay::changeRes(..)-Resolution-change-functions)
* [void restorePrimary()](https://github.com/alec101/OSInteraction/wiki/OSDisplay::changeRes(..)-Resolution-change-functions)
* bool isRendererInUse(uint glRender) WIP

-
-
## osiInput

###Overview
This class holds together every human-interface-device (HID): mouse, keyboard, joysticks, gamepads, gamewheels, holds the numbers of joysticks/gamepads/gamewheels connected to the system and has functions to scan for hot-plugged HIDs, read HID changes (button presses, movement, etc)

###Member functions
* [bool init(int mMode= 1, int kMode= 1)](https://github.com/alec101/OSInteraction/wiki/Input::init())
* [void populate(bool scanMouseKeyboard= false)](https://github.com/alec101/OSInteraction/wiki/Input::populate())
* [void update()](https://github.com/alec101/OSInteraction/wiki/Input::update())
* [void resetPressedButtons()](https://github.com/alec101/OSInteraction/wiki/Input::resetPressedButtons())

###Members
* [osiMouse m (sub)class](https://github.com/alec101/OSInteraction/wiki/Input::Mouse-class)
* [osiKeyboard k (sub)class](https://github.com/alec101/OSInteraction/wiki/Input::Keyboard-class)
* [osiJoystick j (sub)class array](https://github.com/alec101/OSInteraction/wiki/Input::Joystick-class)
* [osiGamePad gp (sub)class array](https://github.com/alec101/OSInteraction/wiki/Input::Gamepad-class)
* osiGameWheel gw (sub)class array - WIP / partially updated, see Joystick
* [struct _Kv Kv](https://github.com/alec101/OSInteraction/wiki/OSinput::member-variables#struct-_kv-kv)
* [string mode1Name](https://github.com/alec101/OSInteraction/wiki/OSinput::member-variables#string-mode1name-mode2name-string-mode3name)
* [string mode2Name](https://github.com/alec101/OSInteraction/wiki/OSinput::member-variables#string-mode1name-mode2name-string-mode3name)
* [string mode3Name](https://github.com/alec101/OSInteraction/wiki/OSinput::member-variables#string-mode1name-mode2name-string-mode3name)
* [struct InputNumbers {..} nr](https://github.com/alec101/OSInteraction/wiki/OSinput::member-variables#struct-inputnumbers--nr)
              




