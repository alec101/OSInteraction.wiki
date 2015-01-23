LIST GOES HERE for functions, to link to this page, maybe link to top, too

##osinteraction member variables

### `osi.present` type `uint64_t`
Holds 'present time', in nanoseconds, since system start (i think...) which is updated when calling osi.checkMSG(). This variable is highly used by internal osi functions.

This variable and every variable that is updated using osi.getNanosecs() will reset every year or so... no precise calculations were done...
-
### `osi.eventTime` type `uint64_t`

Holds the time when the last message or event was received from the operating system, in milliseconds. It is highly used internally by osi - not much use for it otherwise.
-
##osinteraction functions

### `osi.glSwapBuffers(osiWindow *w)`
  Swaps the front and back buffers of the specified window. This function has different names and parameters under each operating system, therefore it is handled by osi.

* `osiWindow *w` - The window that will swap buffers.
-
### `void OSInteraction::swapPrimaryBuffers()`
  Swaps front and back buffers of the primary window (osi.primWin). Calls osi.swapBuffers(osi.primWin).
-
### void osinteraction::glMakeCurrent(renderer, window) (in the future a pixel buffer too)
  Sets the OpenGL renderer (or context) to draw on specified window. Can be set to NULL to clear any currently assigned renderer - any call to OpenGL functions will not work anymore.

* _OSIWindow *w_ - The window that will be the focus of OpenGL. Each window is assigned renderer (context) when it's created. It is a WIP to automate just 1 renderer per graphics card.


###bool checkMSG()
 This is one of the most important functions that must be called in the main program loop, or in a separate thread that does something similar, in order to **check and manage all system messages / events**.

 Calling checkMSG() **updates mouse & keyboard** data (keys pressed, mouse position, everything) when in mode 1 (default).  

 This function, also updates [osi.present](https://github.com/alec101/OSInteraction/wiki/OSInteraction::present-&-OSInteraction::eventTime) variable, that holds current time in nanoseconds since system start.

 

 Returns true if successful (this might change to void, as there is not much that can go wrong)

 Under the hood:
* [WINDOWS] - checks if there are messages from windows and calls processMSG(..) if there are. processMSG is a windows specific function that handles ALL windows messages; it is located in OSInteraction.cpp
* [LINUX] - calls OSInteraction::processMSG(), which is a linux specific function that checks for xwindow events and handles all of them; it is located in OSInteraction.cpp
* [MAC] - calls processMSG(), which is a OSX specific function that checks for events sent by the system, and handles all of then it is located in OScocoa.mm, as it uses some Objective-C calls (unavoidable, unfortunately)

###void startThread(void (void *func))
 WIP - only windows variant works ATM


###void setProgramIcon(string file)
  Sets the program icon. This function must be called before any window is created. There's the option to set the window icon with osiWindow::setIcon(fileName) function too, for each window, after it's created. The only supported image files are PNG and TGA (atm), with internal formats RGB 24bit or RGBA 32bit.


###void getNanosecs(uint64 *out) / void getMicrosecs(uint64 *out) / void getMillisecs(uint64 *out)
  These functions return current time in nanoseconds / microseconds / milliseconds, since system start. Very fast / precise functions.

 Under the hood:
* [WINDOWS] - it's using QurerryPerformance func (No, it is not unsafe, it has been patched some years ago - do some research)
* [LINUX] - using clock_gettime. the CLOCK_MONOTONIC timer.
* [MAC] - using mach.h


###void exit(int retVal)
  Basically the normal exit(int) function, but on some operating systems it is named differently, so calling this function will make life easier


###createGLwindow(OSIWindow *w, OSIMonitor *m, string name, int dx, int dy, int8 bpp, int8 mode, short freq= 0)
One of the key functions in any program that is using OSi. It creates an OpenGL window on a specified monitor. The window can be any type and size.

_OSIWindow w_ - Specify a Window class that will hold all the needed data. Any osi.win[_n_] will do, as long as it is not already in use. **A special window is osi.win[0]** which is the **primary window** - this window **has** to be created, and be created first, if multiple windows will be created.

_OSIMonitor *m_ - Specify a monitor from osi.display.monitor[_n_].  Be shure to call **osi.display.populate()** before calling createGLwindow, so osi.display will hold all the data on every monitor on the system.

_string name_ - Specify a name for the window. Program name, or if a secondary window, any name that will describe the window. This name will be used in the window title bar.

_int dx, int dy_ - Specify the window size. _dx_ is the width and _dy_ is the height. If the specified mode is 3 or 4, these parameters will be ignored. See more on _mode_ parameter.

_int8 bpp_ - Specify the bits per pixel OpenGL will use to draw on this window. This parameter might be erased, as 16bpp is not working ATM, and it might be never implemented...

_int8 mode_ - Specify the window mode or type:
* MODE 1: Windowed - _dx_ and _dy_ will hold the window size. This is a normal window that can be resized & everything.
* MODE 2: Fullscreen - _dx_ and _dy_ will hold the requested **monitor resolution**. The monitor **will** change resolution in case it is not already in the specified size. If using multiple windows on multiple monitors, OSi will try to rearrange all the monitors after the resolution changes, but OSi is **not** Windows XP control panel or something similar, so there _is_ the option to change different monitors resolutions, but if the user has arranged 7 monitors in a flower shape, for example, there is no way to be sure that OSi's rearranging algorithm (which is a simple one) will satisfy the user.
* MODE 3: Fullscreen window - this mode should be the most used type of window. It creates the window on the specified monitor, using the current monitor resolution. _dx_ and _dy_ are **ignored** as no resolution change will happen. Taskbars on all operating systems will be hidden, and the window will act like in MODE 2.
* MODE 4: Fullscreen window on all monitors. Selecting this mode, will create the window, spanning it on all available monitors with the largest possible size. Parameters _dx_ and _dy_ will be **ignored** as the window size will be auto-computed. On systems with only 1 graphics card, this might be a faster/easier way to draw on multiple monitors than creating multiple windows on each monitor, but the latter is a viable option too.

_short freq_ - Frequency of the monitor. By default is 0, meaning, the default frequency will be used. If no _default_ exists on a specific operating system, 60Hz will be tryed, then 59Hz. If these 2 frequencies are not available, the first frequency in display.monitor[_n_] will be used. If there is a specified frequency, OSi will try to change the monitor resolution to match it.



