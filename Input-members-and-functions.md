##osiInput::init()


Overview

This function must be called after a main window was created. It initializes all the HIDs and drivers that Input class uses. By default, the mouse mode and keyboard mode are set to be updated using system events, or messages. This mode is the only mode that works on all operating systems.

To initialize the mouse and keyboard to use a different driver / way to update their internal values, call in.init(_n_, _n_) using different values for first and second parameter (first is mouse and second keyboard). Check Mouse class and Keyboard class for further info on their modes.

Under Windows, this function initializes Direct Input, as it needs some function calls to start-up. Also, if using Direct Input, a primary window MUST BE CREATED BEFORE calling in.init() as Direct Input 'aquires' mouse/keyboard for specific windows

Under Mac, init() starts-up the API that handles all the HIDs.

-
##void populate(bool scanMouseKeyboard= false)

This is a vital function for OSi, as it scans for every HID that is attached to the system.

It is possible to call this function every second or so, to scan for joystick hot-plugs, but unfortunately, some drivers (Direct Input and Linux `dev/jsXX` method) take a VERY long time to scan for HIDs.

It is advised to scan for HID hot-plugs only when a game is in a menu or something similar.

After `in.populate()` is called, `in.nr` struct holds all the number of joysticks/gamepads/gamewheels that were found on the system and any one of them can be activated (or all of them...): `in.j[0].activate()` activates joystick 0, signaling OSi to update it's internal values.

Under the hood:

Under Windows, there is a very useful system message that is used to auto call in.populate(), so hot-plugging works under Windows, same with Macs. Linux does not have such a simple message, unfortunately, and it takes forever to scan for new HIDs... this is the only downside Linux has, i found.

-
##void update()

Calling this function, updates all the HIDs **that are active**. If the mouse or keyboard are in a different mode than 1, this function updates their internal values too.

This function **should be placed in the main program loop** or on a different thread that only updates human-interface-devices.








-
##void Input::resetPressedButtons()

This function can be called to reset every HID's buttons that is handled by OSi. It is auto-called when the program loses focus (alt-tab / cmd/tab or something similar).



