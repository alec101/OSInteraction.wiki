struct _Kv Kv
------------

This structure holds keyboard key codes. It is used in combination with the Keyboard class: `in.k.key[Kv.esc]` is the key state of the escape key. It is auto-updated when the constructor of Input class, using Kv.populate(). Of course, it works under all operating systems.

It is defined in OSinput.h and Kv.populate() is found in OSchar.cpp

string mode1Name, mode2Name, string mode3Name
-------------------------------------------

These strings hold the driver name for Joysticks type of hids (including gamepads and gamewheels).

Under windows, mode 2 is Direct Input and mode 3 is XInput. Mode 1 works on all systems (disabled atm on windows, as winmm uses Direct Input at core), it is the 'system default' driver. If in the future a new driver is found for Linux or Mac, it will be implemented and it's name will be held in these strings.

