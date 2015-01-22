Overview
-------
 This class handles everything about gamepads.

There are 20 total gamepad classes in Input class. The first 8 are reserved for system managed gamepads, the next 8 are used for Direct Input compatible gamepads, and the final 4 are used for XInput compatible gamepads. Under Linux and Mac, only the first 8 are used atm, as these systems have no other type of drivers, like in Windows.

[Joystick class](https://github.com/alec101/OSInteraction/wiki/Input::Joystick-class) updates internal data for gamepads and gamewheels.

At a first glance, the design of gamepad handling is too over-complicated, **but** a lot of thinking was put into it. Example: a split-screen game - player 1 uses a directInput compatible gamepad, player 2 uses an XInput compatible device. Player 1 would use in.gp[8] and player 2 would use in.gp[17]. Another neat thing, if a specific gamepad is discovered by both XInput and directInput, osi lets the game/user choose which driver to use- it will be listed under both gamepads 8-15 and gamepads 16-19.

Usage
-----

In order to use a gamepad, you need to check if it's 'mode' var is not 0. If it's mode is 1, 2 or 3, it means there's a physical gamepad attached and this particular gamepad slot handles it. If it's mode is 0, it means no gamepad is attached to this slot.

    if(in.gp[0].mode)       // there's a gamepad connected to this slot ?
      in.gp[0].activate();  // activate this gamepad, signaling osi to update it's internal values (axis/buttons)

      // main game loop
      while(1) {
        in.update(); // updates mouse/keyboard and _all active joysticks/gamepads/gamewheels_
        // now you can read it's status (axis/buttons)
        if(in.gp[0].but[0])
          printf("button 0 is pressed\n");
        if(in.gp[0].rx== 32767)
          printf("gamepad0 right stick x axis is all the way to the right\n");
      }
    }

###Gamepad axis

Let's say a DirectInput gamepad is connected to `in.gp[8]` (directInput gamepads are on slots 8-15).

It's `in.gp[8].mode` would be 2

`in.gp[8].lx` is the left stick, x axis (lx = left stick x). It's value range is from -32767 to +32767.

`in.gp[8].ly` is the left stick, y axis (ly = left stick y). It's value range is from -32767 to +32767.

`in.gp[8].rx` is the right stick x axis (rx = right stick x). It's value range is from -32767 to +32767.

`in.gp[8].ry` is the right stick y axis (ry = right stick y). It's value range is from -32767 to +32767.

`in.gp[8].lt` is the left trigger (lt = left trigger). It's value range is from 0 to 65534.

`in.gp[8].rt` is the right trigger (rt = right trigger). It's value range is from 0 to 65534.

`in.gp[8].pov' is the D-pad. It's value is in degrees * 100, so if the up button is pressed, up is at 0 degrees. If the down button is pressed, the down button is at 180 degrees * 100= 18000. The left button would be at 90 degrees, therefore it's value would be 90*100= 9000, etc.

The D-pad 'null' position or 

`in.gp[8].u` and `in.gp[8].v` are the 'u' and 'v' axis. Maybe in the future the gamepads will have an aditional axis, who knows. Atm, not used, but it's updated with the drivers.

###Gamepad buttons

The same in.gp[8] would have `in.gp[8].maxButtons` number of buttons. Xbox and Playstation compatible gamepads butons were unified so on both type of gamepads `in.gp[8].but[0]` has the same physical slot.

`in.gp[8].but[0] - Xbox X / PS3 square button

`in.gp[8].but[1] - Xbox A / PS3 X button

`in.gp[8].but[2] - Xbox B / PS3 circle button

`in.gp[8].but[3] - Xbox Y / PS3 triangle button

`in.gp[8].but[4] - Xbox/PS3 left shoulder/bumper

`in.gp[8].but[5] - Xbox/PS3 right shoulder/bumper

`in.gp[8].but[6] - Xbox back / PS3 select button

`in.gp[8].but[7] - Xbox start / PS3 start button

`in.gp[8].but[8] - Xbox/PS3 left stick push button

`in.gp[8].but[9] - Xbox/PS3 right stick push button



Gamepad Members
--------------

* `short mode` - The mode this particular gamepad is updated, or not, if the mode is 0. See [Joystick class](https://github.com/alec101/OSInteraction/wiki/Input::Joystick-class#joystick-members) for further info.

* `string name` - Gamepad name (product name).
* `short type` - The type of the gamepad. This value can be changed any time, modifying how the gamepad is updated. **Type 0** - ps3 compatible, **Type 1** Xbox compatible. This is a pretty important variable that should be able to be modified by the user. OSi tries to determine if the Gamepad is Xbox or PS3 compatible, but there are lots of various types of gamepads on the market.
* `short maxButtons` Number of buttons the Gamepad has.
* `long lx, ly` - Left stick axis x and y. Ranges -32767 to +32767.
* `long rx, ry` - Right stick axis x and y. Ranges -32767 to +32767.
* `long lt, rt` - Left and right triggers. Ranges 0 to +65534.
* `long u, v` - Extra axis, OSi tries to update. Ranges -32767 to +32767.
* `long pov` - Point of view hat in degrees. 0 is up, 180 down. Ranges 0 to 35900 (degrees x 100), -1 is the null position.
* `uint8_t *but` - Buttons state. 0 means button is up, or depressed, any other positive value means the button is pressed. There are  MAX_JOYSTICK_BUTONS  number of buttons.
* `int32_t butPressure[]` - If the button is pressed, it holds the button pressure, values from 0 to 65534. I honestly didn't know this existed...
* `uint64 butTime[]` - Holds the time when the button started to be pressed.
* `uchar *butPrev` - Holds the previous button states, same as  b[] . Mainly used internally, to know if a button just changed state, but could be useful for a program too.
* `osiButLog butLog[]` -  - This is a history of last 16 or so buttons that were pressed ( MAX_KEYS_LOGGED ). It can be used to know if the user double tapped a button as it holds the time every button was pressed and released and how long it was held pressed, for example. Many other useful things can be done with this history (combos etc).

* `void activate()` - Activates the gamepad, if it's mode is not 0, signaling to update internal values & grabs exclusive control of the gamepad if the driver has the possibility.
* `void deactivate()` - Deactivates & ungrabs exclusive control of the gamepad
* `void resetButtons()` - Clears all button buffers & resets logged buttons. Used in case of alt-tab or something 
similar, automatically. Can be useful to call in a specific scenarios.
* `void resetAxis()` - resets all gamepad axis to 0 / null position.
* `bool grab()` - grab exclusive control of the device (if possible). By default joysticks/gamepads/gamewheels are auto-grabbed
* `bool ungrab()` - lose exclusive control of the device.

-
* `void update()` - Internal - see Joystick class 
* `void aquire()` - Internal - see Joystick class
* `void unaquire()` - Internal - see Joystick class

