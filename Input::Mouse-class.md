### Overview
  This class handles everything about the mouse HID. It needs a call to Input::init() (in.init()) after primary window creation. By default, it's internal variables are autoupdated by operating system events (or messages). There are more modes in which the mouse variables can be updated, but they will not work on every operating system. Check Mouse::mode for further info.

### Members
* `int16 mode` - This is the mode in which the mouse class will function. Call `Input::init(..)` to change this variable.

**Mode 1** - The mouse will be updated with system events. This mode works on every operating system, and is the default mode.

**Mode 2** - Use in.m.update() function to manually update the mouse values. This mode works only in Windows

**Mode 3** - Direct Input - use in.m.update(), which uses DInput functions to update the mouse. It works only in Windows, ofc.

* `int x, y` - Current mouse position.
* `int oldx, oldy` - Previous mouse position - can be useful in many ways.

* `int dx, dy` - Delta x and y since last read. In combination with centering the mouse after every delta read, this can be used in a first person perspective game or something similar. Mouse position could be computed using these delta values.
* `int wheel` Wheel delta rotation in generic units, since last `in.update()` check.
* _struct osiMouseButton but[MAX_MOUSE_BUTTONS]_ - This structure handles all mouse buttons. `but[_n_].down` is true if the button is currently pressed. `but[_n_].timeStart` - If the button is down, this holds the time in milliseconds it started to be pressed. `but[_n_].lastDT` - How long this button was down last time it was pressed, in milliseconds. `but[_n_].lastTimeStart` - When this button was down last time it was pressed. `but[_n_].lastTimeEnded` - When this button was released last time it was pressed. 

* `bool init(short mode)` This is the mouse init function. It is called by Input::init(..) main function. Can be called to manually initialize the mouse, without initializing any other HID.

* `void update()` - It is useless if mouse is in mode 1. Under mode 2 & 3 this is the main function to update every mouse variable.

* `bool grab()` - WIP Grabs exclusive control of the mouse, if possible.
* `bool ungrab()` - WIP Lose exclusive control of the mouse. 
* `void resetButtons()` - Resets all buttons in case of alt-tab or something similar. Can be called any time. `Input::resetAllButtons()` resets all buttons/keys of all active HIDs.


