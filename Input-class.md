Overview
--------

This class holds together every human-interface-device (HID): mouse, keyboard, joysticks, gamepads, gamewheels, holds the numbers of joysticks/gamepads/gamewheels connected to the system and has functions to scan for hot-plugged HIDs, read HID changes (button presses, movement, etc)

Class members
-------------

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

