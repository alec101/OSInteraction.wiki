struct _Kv Kv
------------

This structure holds keyboard key codes. It is used in combination with the Keyboard class: `in.k.key[Kv.esc]` is the key state of the escape key. It is auto-updated when the constructor of Input class, using Kv.populate(). Of course, it works under all operating systems.

It is defined in OSinput.h and Kv.populate() is found in OSchar.cpp

string mode1Name, mode2Name, string mode3Name
-------------------------------------------

These strings hold the driver name for Joysticks type of HIDs (including gamepads and gamewheels).

Under windows, mode 2 is Direct Input and mode 3 is XInput. Mode 1 works on all systems (disabled atm on windows, as winmm uses Direct Input at core), it is the 'system default' driver. If in the future a new driver is found for Linux or Mac, it will be implemented and it's name will be held in these strings.

struct InputNumbers {..} nr
--------------------------

This struct holds all the found HIDs (joystick/gamepads/gamewheels), when the Input::populate() is called. There numbers for every driver that OSi handles. 

`nr.jFound` - total number of joysticks that were found.

`nr.gpFound` - total number of gamepads that were found.

`nr.gwFound` - total number of gamewheels that were found.

`nr.jOS` - number of mode 1 joysticks that were found (`in.j[0-7]`).

`nr.gpOS` - number of mode 1 gamepads that were found (`in.gp[0-7]`).

`nr.gwOS` - number of mode 1 gamewheels that were found (`in.gw[0-7]`).

Under Windows, mode 2 joysticks/pads/wheels are found/managed using Direct Input.

`nr.jT2` - number of mode 2 joysticks that were found (`in.j[8-15]`).

`nr.gpT2` - number of mode 2 gamepads that were found (`in.gp[8-15]`).

`nr.gwT2` - number of mode 2 gamewheels that were found (`in.gw[8-15]`).

Under Windows, mode 3 joysticks/pads/wheels are found/managed using XInput

`nr.jT3` - number of mode 3 joysticks that were found (`in.j[16-19]`).

`nr.gpT3` - number of mode 3 gamepads that were found (`in.gp[16-19]`).

`nr.gwT3` - number of mode 3 gamewheels that were found (`in.gw[16-19]`).


