Overview
-------

The Joystick class scans for every joystick it can find on the system and updates it's internal data when a movement on the joystick is made or a button is pressed.

There are 20 total joystick classes in Input class. The first 8 are reserved for system managed joysticks, the next 8 are used for Direct Input compatible joysticks, and the final 4 are used for XInput compatible joysticks. Under Linux and Mac, only the first 8 are used atm, as these systems have no other type drivers, like Windows. 

Input class will report the number of joysticks that were found under each driver, and the program is responsible to 'activate' any of the joysticks (more than 1 can be active). Activating a joystick tells Input class to update it's internal data, so the program can read from `in.j[_n_]` joystick changes.

After a joystick is activated, a call to `in.update()` will update every joystick that is activated (plus the keyboard and mouse, in case they are not in usage mode 1)

The joystick class handles the gamepad and gamewheel classes too, it is up to the program to decide how to use the found HID (human interface device). This way allows for user customization of the device - OSi reports a HID found, it's name, what driver found it, and the user can (if the program was made to allow it) to use the found HID as a joystick or as a gamepad or as a gamewheel.

There are many types of joysticks / gamepads / gamewheels / other devices on the market, this way it should allow for a very wide variety to actually work. Today's games require strict 'x-box 360' pads or something similar, and they will just not even try to search for anything else, or customize the found pad (maybe it's a different model ... maybe has additional buttons...)

Using a osiJoystick class
-----------------------

In order to use a joystick, you need to check if it's 'mode' var is not 0. If it's mode is 1, 2 or 3, it means there's a physical joystick attached and this particular joystick slot handles it. If it's mode is 0, it means no joystick is attached to this slot.

    if(in.j[0].mode)       // there's a joystick connected to this slot ?
      in.j[0].activate();  // activate this joystick , signaling osi to update it's internal values (axis/buttons)

      // main game loop
      while(1) {
        in.update(); // updates mouse/keyboard and _all active joysticks/gamepads/gamewheels_
        // now you can read it's status (axis/buttons)
        if(in.j[0].but[0])
          printf("joystick 0 button 0 is pressed\n");
        if(in.j[0].rx== 32767)
          printf("joystick 0 right stick x axis is all the way to the right\n");
      }
    }

###Joystick axis
Let's say a DirectInput joystick is connected to `in.j[8]` (directInput joysticks are on slots 8-15).

It's `in.j[8].mode` would be 2

`in.j[8].x` is the main stick x axis. It's value range is from [-32767 0null +32767].

`in.j[8].y` is the main stick y axis. It's value range is from [-32767 0null +32767].

`in.j[8].throttle` joystick throttle. Value range [-32767 0null +32767].

`in.j[8].rudder` joystick rudder. Value range [-32767 0null +32767].

`in.j[8].pov` point-of-view hat. The value is in degrees *100 for extra precision [-1null 0 +35999].

There are some extra axis, x2, y2, u and v. these are extra axis, they are updated if they are present on the physical joystick.

###osiJoystick buttons

`in.j[8].maxButtons` holds the maximum number of buttons present on the joystick. `in.j[8].but[0]` to `in.j[8].but[maxButtons- 1]` are all the possible joystick buttons.

Joystick Members
---------------

* `short mode` - The mode this particular joystick is updated, or not, if the mode is 0.

**Mode 0** - The joystick is not in used. Can check against this value to know if the joystick can be activated. All 20 joysticks in Input class can be in this mode.

**Mode 1** - First 8 Joysticks in Input class (`in.j[0]` - `in.j[7]`). System handled joystick. Under Linux, using `/dev/jsXX`, under Mac using specific a API (there are 2 ways to update a HID under mac, but the other one is _very_ old and very hard to implement), under Windows, winmm uses Direct Input, so mode 1 is disabled atm, as just using joystics that run in mode 2 is plain better.

**Mode 2** - Joysticks 9- 16 (`in.j[8]` - `in.j[15]`). Windows only Direct Input- the other systems don't have a second type of 'driver' to handle joysticks. 

**Mode 3** - Joysticks 17-20 (`in.j[16]` - `in.j[19]`). Windows only XInput. Usually only XBox pads are found using XInput, but who knows what might happen in the future... The option to use the found HID as a Gamewheel or Joystick is avaible.

Both XInput and Direct Input can be used at the same time. Yes, it is possible, do not listen what the lazy companies tell you :)

* `string name` - Joystick name (product name). Just that.
* `int16 maxButtons` - The number of buttons the joystick has.
* `bool active` - If true, the joystick is being active and updated. Use `in.j[_n_].activate()` to switch it on.
* `int32 x, y` - Main joystick stick x axis and y axis. Ranges from -32767 to +32767.
* `int32 x2, y2` - A secondary axis, usually not used, but it is reserved for future. (range -32767 to +32767)
* `int32 throttle` - The joystick throttle or 3rd axis. Ranges from 0 to 65534
* `int32 rudder` - The joystick rudder or 4th axis. Ranges from 0 to 65534
* `int32 u, v` - Reserved, they might be active on some joysticks. Ranges from -32767 to +32767
* `int32 pov` - Point of view hat. It is an angle, in degrees. 0 is pointing up, 90 pointing right, etc. The values can be very accurate (from degree to degree). Ranges from 0 to 35900 (degrees multiplied by 100, for reserved accuracy).
* `uchar *but` - Buttons state. 0 means button is up, or depressed, any other positive value means the button is pressed. There are `MAX_JOYSTICK_BUTONS` number of buttons.
* `long butPressure[]` - If the button is pressed, it holds the button pressure, values from 0 to 65534. I honestly didn't know this existed...
* `uint64 butTime[]` - Holds the time when the button started to be pressed
* `uchar *butPrev` - Holds the previous button states, same as `but[]`. Mainly used internally, to know if a button just changed state, but could be useful for a program too.
* `osiButLog butLog[]` - This is a history of last 16 or so buttons that were pressed (`MAX_KEYS_LOGGED`). It can be used to know if the user double tapped a button as it holds the time every button was pressed and released and how long it was held pressed, for example. Many other useful things can be done with this history (combos etc)


* `void activate()` - Activates the joystick, **if it's mode is not 0**, signaling to update internal values & grabs exclusive control of the Joystick if the driver has the possibility.
* `void deactivate()` - Deactivates & ungrabs exclusive control of the joystick
  
* `void resetButtons()` - Clears all button buffers & resets logged buttons. Used in case of alt-tab or something similar, automatically. Can be useful to call in a specific scenarios.
* `void grab()` - Grabs exclusive control of the device (if possible). Used internally, mainly by `activate()`. By default, all joysticks/gamepads/gamewheels are auto-grabbed.
* `void ungrab()` - Ungrab exclusive control of the device. Used internally.
* `void update()` - Main update function. This is called by `in.update()` if the joystick is active, to update it's internal values. This updates the linked Gamepad and Gamewheel classes. Ex: `in.j[1].update()` updates both `in.gp[1]` and `in.gw[1]`. Calling `in.update()` is recommended.
