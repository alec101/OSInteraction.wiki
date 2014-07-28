### Overview
  This class handles everything about the mouse HID. It needs a call to Input::init() (in.init()) after primary window creation. By default, it's internal variables are autoupdated by operating system events (or messages). There are more modes in which the mouse variables can be updated, but they will not work on every operating system. Check Mouse::mode for further info.

### Members
* _short mode_ - This is the mode in which the mouse class will function. Call Input::init(..) to change this variable.

**Mode 1** - The mouse will be updated with system events. This mode works on every operating system, and is the default mode.

**Mode 2** - Use in.m.update() function to manually update the mouse values. This mode works only in Windows

**Mode 3** - Direct Input - use in.m.update(), which uses DInput functions to update the mouse. It works only in Windows, ofc.

* _bool useDelta_ - Setting this to true, will make the class use dx and dy variables. In combination with centering the mouse after every delta read, this can be used in a first person perspective game or something similar. Mouse position could be computed using these delta values. (x,y, oldx, oldy are still updated)

* _int x, y_ - Current mouse position.
* _int oldx, oldy_ - Previous mouse position - can be useful in many ways.

 delta x,y since last read. when program reads them, either set them to 0 after each read, or use getDx() & getDy()
* _int dx, dy_ - Delta x and y since last read. After read, they must be set to 0, or call resetDeltas() at the end of the frame. Check _useDelta_ bool for further info.
* _inline int getDx()_ Returns mouse delta movement on y axis, then resets it to 0.
* _inline int getDy()_ Returns mouse delta movement on x axis, then resets it to 0.

* _int wheel_ Wheel delta rotation in generic units. Get the number of units rotated then set <wheel> to 0; or use getWheelDu();
* _inline int getWheelDu()_ Returns wheel delta units, then resets it to 0
* _struct Button b[MAX_MOUSE_BUTTONS]_ - This structure handles all mouse buttons. **b[_n_].down** is true if the button is currently pressed. **b[_n_].timeStart** - If the button is down, this holds the time in milliseconds it started to be pressed. **b[_n_].lastDT** - How long this button was down last time it was pressed, in milliseconds. **b[_n_].lastTimeStart** - When this button was down last time it was pressed. **b[_n_].lastTimeEnded** - When this button was released last time it was pressed. 

* _bool init(short mode)_ This is the mouse init function. It is called by Input::init(..) main function. Can be called to manually initialize the mouse, without initializing any other HID.

* _void update()_ - It is useless if mouse is in mode 1. Under mode 2 & 3 this is the main function to update every mouse variable.

* _bool aquire()_ - Grabs exclusive control of the mouse, if possible.
* _bool unaquire()_ - Lose exclusive control of the mouse.
* _void resetButtons()_ - Resets all buttons in case of alt-tab or something similar. Can be called any time. Input::resetAllButtons() resets all buttons/keys of all active HIDs.


