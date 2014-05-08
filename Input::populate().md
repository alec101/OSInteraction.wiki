void populate(bool scanMouseKeyboard= false)

Overview
--------

This is a vital function for OSi, as it scans for every HID that is attached to the system.

It is possible to call this function every second or so, to scan for joystick hot-plugs, but unfortunately, some drivers (Direct Input and Linux `dev/jsXX` method) take a VERY long time to scan for HIDs.

It is advised to scan for HID hot-plugs only when a game is in a menu or something similar.

After `in.populate()` is called, `in.nr` struct holds all the number of joysticks/gamepads/gamewheels that were found on the system and any one of them can be activated (or all of them...): `in.j[0].activate()` activates joystick 0, signaling OSi to update it's internal values.

-
-
Under Windows, there is a very useful system message that is used to auto call in.populate(), so hot-plugging works under Windows, same with Macs. Linux does not have such a simple message, unfortunately, and it takes forever to scan for new HIDs... this is the only downside Linux has, i found.

