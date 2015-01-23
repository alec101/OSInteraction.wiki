This structure holds the most important program 'flags'. These flags are mostly updated when receiving operating system messages / events.

###flags.haveFocus
When the program have focus, or is 'active', this flag is set to **true**.
If the user alt-tabs (cmd-tabs) away, the program is in the background and OSI sets this flag to **false**.

This is a very important flag, that should be checked in the main program loop. When the program doesn't have focus, it should be put in a pause mode or a low framerate mode, and be aware that joysticks/gamepads/gamewheels cannot be read (they can be read, under some operating systems, but it is not something that will work on every OS, so just avoid reading from any human interface device while in background)
###flags.minimized
**true:** - the program is minimized or iconified

Usually when minimized, the program loses focus too, so flags.haveFocus is false. This flag is mostly informal, not much can be done with it - flags.haveFocus has more importance.
###flags.exit
If this flag is **true**, the system wants to close the program, and exit program functions / save game functions should be called.

This flag is set to true when the 'x' (close) button is pressed on any program window, or alt-f4 (cmd-f4) is pressed. It is possible to bypass alt-f4 and disable it (maybe in the future OSI will have an option to disable alt-f4)
###flags.keyPress
**true:** - a keyboard key is pressed (any key)
###flags.buttonPress
**true:** - a mouse button is pressed (any button)
###flags.HIDlostConnection
**true:** - one of the joysticks/gamepads/gamewheels lost physical connection (unplug)- a rescan with in.populate() should be done in this case - a rearrange of the used HIDs - etc
###flags.windowResized
**true:** - signals that one of the windows was resized. A check to each used windows should be made and a resize of the OpenGL drawing area should be made (aspect ratio, etc)

