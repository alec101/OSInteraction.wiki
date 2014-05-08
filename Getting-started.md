  OSInteraction was designed to be FAST, SIMPLE and have EASILY READABLE code (If my bad english is readable, ofc! I'm sorry for this part, but it is not my main language). The next code example will demonstrate this:

    #include "OSinteraction.h"

    int main() {
    
      osi.display.populate(&osi);
      osi.createGLWindow(&osi.win[0], &osi.display.monitor[0], "Win 0", 400, 400, 32, 1);
      in.init();
    
      while(1) {
        osi.checkMSG();
        in.update();
    
        if(in.k.key[in.Kv.esc])
          break;
      }
    }

  This code should compile (if all libraries are linked correctly) just as it is.

Let's analyze each line:

`#include "../OSInteraction/source/pch.h"` - will include every header needed by osi

`osi.display.populate(&osi);` - this reads every monitor the system has, checks every resolution it supports; basically everything linked to displays

`osi.createGLWindow(&osi.win[0], &osi.display.monitor[0], "Win 0", 400, 400, 32, 1);` - creates an OpenGL window (osi.win[0]) on monitor 0. Window will have the size of 400x400 and oGL will use 32 bits per pixel for rendering. The last parameter sets the window 'mode' as 1, which is 'windowed' (2 is fullscreen, 3 is fullscreen window, 4 will span the window on all monitors the system has)

`in.init();` - initializes the Input class, which handles every HID (mouse, keyboard, joysticks, gamepads, gamewheels). It must be called after the main window is created

The next lines are in the 'main program loop':

`osi.checkMSG();` - checks every message / event that is sent by the system (alt-tabs, updates mouse position, keyboard keys, everything)

`in.update();` - updates every HID (buttons / axis changes for joysticks etc) 

`if(in.k.key[in.Kv.esc]) break;` - checks if escape key is pressed. If it is, breaks from the main program loop so it exits the program.

###This is _everything_ you need to know about the way OSInteraction works :)


***

  The next part is knowing where / how to read keyboard keys / mouse position / different functions work and what they do, etc
 
Keyboard is handled by [Input::Keyboard class](https://github.com/alec101/OSInteraction/wiki/Input::Keyboard-class) (`in.k`)

Mouse is handled by [Input::Mouse class](https://github.com/alec101/OSInteraction/wiki/Mouse-class) (`in.m`)

[Joysticks](https://github.com/alec101/OSInteraction/wiki/Input::Joystick-class) / [Gamepads](https://github.com/alec101/OSInteraction/wiki/Input::Gamepad-class) / Gamewheels are handled by Input class (`in.j[], in.gp[], in.gw[]`) **LINK REQUIRED** 

Monitor data is handled by [Display class](https://github.com/alec101/OSInteraction/wiki/OSinteraction::OSIDisplay-osi.display-subclass) (`osi.display`) (this includes resolution changes for monitors)

Window data is handled by [Window class](https://github.com/alec101/OSInteraction/wiki/OSinteraction::win%5B%5D) (`osi.win[]`)  

Character input is handled by [Input::Keyboard class](https://github.com/alec101/OSInteraction/wiki/Input::Keyboard-class) too (`in.k`)

Keyboard key codes are in [Input::Kv struct](https://github.com/alec101/OSInteraction/wiki/OSinput::member-variables#struct-_kv-kv) (`in.Kv`)

General useful / utility functions are handled by [OSInteraction class](https://github.com/alec101/OSInteraction/wiki/OSInteraction-class) (`osi`)

