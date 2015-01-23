


string mode1Name, mode2Name, string mode3Name
-------------------------------------------

These strings hold the driver name for Joysticks type of HIDs (including gamepads and gamewheels).

Under windows, mode 2 is Direct Input and mode 3 is XInput. Mode 1 works on all systems (disabled atm on windows, as winmm uses Direct Input at core), it is the 'system default' driver. If in the future a new driver is found for Linux or Mac, it will be implemented and it's name will be held in these strings.

struct InputNumbers {..} nr
--------------------------

This struct holds all the found HIDs (joystick/gamepads/gamewheels), when the Input::populate() is called. There numbers for every driver that OSi handles. 

### `nr.jFound`
total number of joysticks that were found.

### `nr.gpFound`
total number of gamepads that were found.

### `nr.gwFound`
total number of gamewheels that were found.

### `nr.jOS`
 number of mode 1 joysticks that were found (`in.j[0-7]`). System driver (linux+mac, windows has none atm).

### `nr.gpOS`
 number of mode 1 gamepads that were found (`in.gp[0-7]`). System driver (linux+mac, windows has none atm).

### `nr.gwOS`
number of mode 1 gamewheels that were found (`in.gw[0-7]`). System driver (linux+mac, windows has none atm).

### `nr.jT2`
 number of mode 2 joysticks that were found (`in.j[8-15]`). DirectInput driver.

### `nr.gpT2`
 number of mode 2 gamepads that were found (`in.gp[8-15]`). DirectInput driver.

### `nr.gwT2`
 number of mode 2 gamewheels that were found (`in.gw[8-15]`). DirectInput driver.

### `nr.jT3`
number of mode 3 joysticks that were found (`in.j[16-19]`). XInput driver.

### `nr.gpT3`
number of mode 3 gamepads that were found (`in.gp[16-19]`). XInput driver.

### `nr.gwT3`
number of mode 3 gamewheels that were found (`in.gw[16-19]`). XInput driver.

-
### `struct _Kv Kv`
This structure holds keyboard key codes. It is used in combination with the Keyboard class: `in.k.key[Kv.esc]` is the key state of the escape key. It is auto-updated when the constructor of Input class, using Kv.populate(). Of course, it works under all operating systems.

It is defined in osiInput.h and Kv.populate() is found in osiChar.cpp

-
-
## osiInput functions

### `osiInput::init()`
This function must be called after a main window was created. It initializes all the HIDs and drivers that Input class uses. By default, the mouse mode and keyboard mode are set to be updated using system events, or messages. This mode is the only mode that works on all operating systems.

To initialize the mouse and keyboard to use a different driver / way to update their internal values, call in.init(_n_, _n_) using different values for first and second parameter (first is mouse and second keyboard). Check Mouse class and Keyboard class for further info on their modes.

Under the hood:

[Windows] - this function initializes Direct Input, as it needs some function calls to start-up. Also, if using Direct Input, a primary window MUST BE CREATED BEFORE calling in.init() as Direct Input 'aquires' mouse/keyboard for specific windows

[MacOS] -init() starts-up the API that handles all the HIDs.

-
### `void populate(bool scanMouseKeyboard= false)`
This is a vital function for OSi, as it scans for every HID that is attached to the system.

It is possible to call this function every second or so, to scan for joystick hot-plugs, but unfortunately, some drivers (Direct Input and Linux `dev/jsXX` method) take a VERY long time to scan for HIDs.

It is advised to scan for HID hot-plugs only when a game is in a menu or something similar.

After `in.populate()` is called, `in.nr` struct holds all the number of joysticks/gamepads/gamewheels that were found on the system and any one of them can be activated (or all of them...): `in.j[0].activate()` activates joystick 0, signaling OSi to update it's internal values.

Under the hood:

Under Windows, there is a very useful system message that is used to auto call in.populate(), so hot-plugging works under Windows, same with Macs. Linux does not have such a simple message, unfortunately, and it takes forever to scan for new HIDs... this is the only downside Linux has, i found.

-
### `void update()`
Calling this function, updates all the HIDs **that are active**. If the mouse or keyboard are in a different mode than 1, this function updates their internal values too.

This function **should be placed in the main program loop** or on a different thread that only updates human-interface-devices.

-
### `void Input::resetPressedButtons()`
This function can be called to reset every HID's buttons that is handled by OSi. It is auto-called when the program loses focus (alt-tab / cmd/tab or something similar).








