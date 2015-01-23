LIST GOES HERE for functions, to link to this page, maybe link to top, too

###Member variables

* [`osiSettings osi::settings`](https://github.com/alec101/OSInteraction/wiki/osi::settings)
* [`osiFlags osi::flags`](https://github.com/alec101/OSInteraction/wiki/osi::flags-struct)
* [`osiWindow osi::win[64]`](https://github.com/alec101/OSInteraction/wiki/osi::win%5B%5D)
* [`str8 osi::cmdLine`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#str8-osicmdline)
* [`int osi::argc` and `char **osi::argv`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#int-osiargc-and-char-osiargv)
* [`str8 osi::path`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#str8-osipath)
* [`uint64_t osi::present`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#uint64_t-osipresent)
* [`uint64_t osi::eventTime`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#uint64_t-osieventtime)
* [`chainList osi::glRenderers`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#chainlist-osiglrenderers)
* [`osiRenderer *glr`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#osirenderer-glr)

###Functions

* [`osi::createGLwindow(osiWindow *w, osiMonitor *m, const char *name, int dx, int dy, int8 mode, int16 freq= 0)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#osicreateglwindowosiwindow-w-osimonitor-m-const-char-name-int-dx-int-dy-int8-mode-int16-freq-0)
* [`osi::glSwapBuffers(osiWindow *w)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#osiglswapbuffersosiwindow-w)
* [`void osi::swapPrimaryBuffers()`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#void-osiswapprimarybuffers)
* [`void osi::glMakeCurrent(osiRenderer *r, osiWindow *)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#void-osiglmakecurrentosirenderer-r-osiwindow-)
* [`bool osi::checkMSG()`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#bool-osicheckmsg)
* [`void osi::setProgramIcon(const char *file)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#void-osisetprogramiconconst-char-file)
* [`void osi::getNanosecs(uint64 *out)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#void-osigetnanosecsuint64-out)
* [`void osi::getMicrosecs(uint64 *out)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#void-osigetmicrosecsuint64-out)
* [`void osi::getMillisecs(uint64 *out)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#void-osigetmillisecsuint64-out)
* [`void osi::exit(int retVal)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#void-osiexitint-retval)
* [`osiRenderer *assignRenderer(osiWindow *w)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#osirenderer-assignrendererosiwindow-w)
* [`osiRenderer *createRendererMon(osiMonitor *m)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#osirenderer-createrenderermonosimonitor-m)
* [`osiRenderer *createRendererWin(osiWindow *w)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#osirenderer-createrendererwinosiwindow-w)
* [`void delRenderer(osiRenderer *)`](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#void-delrendererosirenderer-)





-
### `str8 osi::cmdLine`
The full program command line string, untouched. Same as calling GetCommandLine() under Windows, but on the other systems, it is not that easy to get, therefore this was placed in osinteraction. The string internal format is UTF8, `cmdLine.d` is the string's buffer (uint8_t).

-
### `int osi::argc` and `char **osi::argv`
Basically cloning the `main(int argc, char **argv)` parameters. Under windows, the main function transforms into `WinMain(blabla wayDifferentParameters)`, therefore, your program can't rely on the `main(argc, **argv)` parameters. Using `osi.argc` and `**osi.argv`, ensures that your code will be the same on all operating systems. Each osi.argv[] format is UTF-8.

-
### `str8 osi::path`
This is the program path, might come in handy. You can access `path.d` which is the str8 class's internal buffer (uint8_t), UTF-8 format.

-
### `uint64_t osi::present`
Holds 'present time', in nanoseconds, since system start (i think...) which is updated when calling osi.checkMSG(). This variable is highly used by internal osi functions.

This variable and every variable that is updated using osi.getNanosecs() will reset every year or so... no precise calculations were done...

-
### `uint64_t osi::eventTime`

Holds the time when the last message or event was received from the operating system, in milliseconds. It is highly used internally by osi - not much use for it otherwise.

-
### `chainList osi::glRenderers`

  Each renderer when is created, is added in this list of chainList nodes. * `osi.glRenderers.nrNodes` is the number of created renderers that osi can use.

### `osiRenderer *glr`

  Currently active renderer (the osi.glMakeCurrent() one). This can be null, meaning there's no renderer active.





-
-
##osinteraction functions

### `osi::glSwapBuffers(osiWindow *w)`
  Swaps the front and back buffers of the specified window. This function has different names and parameters under each operating system, therefore it is handled by osi.

* `osiWindow *w` - The window that will swap buffers.

-
### `void osi::swapPrimaryBuffers()`
  Swaps front and back buffers of the primary window (osi.primWin). Calls osi.swapBuffers(osi.primWin).

-
### `void osi::glMakeCurrent(osiRenderer *r, osiWindow *)`
  Sets the OpenGL renderer (or context) to draw on specified window. Can be set to NULL to clear any currently assigned renderer - any call to OpenGL functions will not work anymore.

* `osiRenderer *r` - The renderer that will be made the currently active renderer
* `osiWindow *w` - The window that the renderer will draw on.

WIP: glMakeCurrent will be expanded to work with pixel buffers, not only windows

-
### `bool osi::checkMSG()`
 This is one of the most important functions that must be called in the main program loop, or in a separate thread that does something similar, in order to **check and manage all system messages / events**.

 Calling checkMSG() **updates mouse & keyboard** data (keys pressed, mouse position, everything) when in mode 1 (default).  

 This function, also updates [osi.present](https://github.com/alec101/OSInteraction/wiki/osi-members-and-functions#uint64_t-osipresent) variable, that holds current time in nanoseconds since system start.

  Returns true if any message/event was processed.

 Under the hood:
* [WINDOWS] - checks if there are messages from windows and calls processMSG(..) if there are. processMSG is a windows specific function that handles ALL windows messages; it is located in OSInteraction.cpp
* [LINUX] - calls OSInteraction::processMSG(), which is a linux specific function that checks for xwindow events and handles all of them; it is located in OSInteraction.cpp
* [MAC] - calls processMSG(), which is a OSX specific function that checks for events sent by the system, and handles all of then it is located in OScocoa.mm, as it uses some Objective-C calls (unavoidable, unfortunately)

-
### `void osi::setProgramIcon(const char *file)`
  Sets the program icon. This function must be called before any window is created. There's the option to set the window icon with osiWindow::setIcon(fileName) function too, for each window, after it's created. The only supported image files are PNG and TGA (atm), with internal formats RGB 24bit or RGBA 32bit.

-
### `void osi::getNanosecs(uint64 *out)`
### `void osi::getMicrosecs(uint64 *out)`
### `void osi::getMillisecs(uint64 *out)`
  These functions return current time in nanoseconds / microseconds / milliseconds, since system start. Very fast and precise functions.

 Under the hood:
* [WINDOWS] - it's using QurerryPerformance func (No, it is not unsafe, it has been patched some years ago - do some research)
* [LINUX] - using clock_gettime. the CLOCK_MONOTONIC timer.
* [MAC] - using mach.h

-
### `void osi::exit(int retVal)`
  Basically the normal exit(int) function, but on some operating systems it is named differently, so calling this function will make life easier

### `osiRenderer *assignRenderer(osiWindow *w)`
Create or assign a renderer to selected window, using current settings from `osi.settings`. Returns a pointer to the renderer or null if failed, somehow. Assign renderer is used internally by the window creator, to assign a renderer to the window, based on the current settings from `osi.settings`. This function might be flagged as internal, and made private in the future, because when using/creating custom renderers, this function is not used at all.

### `osiRenderer *createRendererMon(osiMonitor *m)`
Create a custom renderer, that will surely work on selected monitor. Returns the created renderer, or null if failed. Before creating a renderer, you can check/set [`osi.settings`](https://github.com/alec101/OSInteraction/wiki/osi::settings) to define what parameters the renderer should have. These are mainly standard OpenGL settings.

This is the main function to use when creating custom renderers that are not yet assigned to any window / no window is assigned to it.

-
### `osiRenderer *createRendererWin(osiWindow *w)`
WIP create a custom renderer, that will be asigned to specified window WIP

-
### `void delRenderer(osiRenderer *)`
Deletes the specified renderer and makes shoure that windows and monitors that used it, know about it.

-
### `osi::createGLwindow(osiWindow *w, osiMonitor *m, const char *name, int dx, int dy, int8 mode, int16 freq= 0)`
One of the key functions in any program that is using osi. It creates an OpenGL window on a specified monitor. The window can be any type and size.

* `osiWindow w` - Specify a Window class that will hold all the needed data. Any `osi.win[_n_]` will do, as long as it is not already in use. The first window that is created, will be flagged as the primary window, and `osi.primWin` will point to it.

* `osiMonitor *m` - Specify a monitor from `osi.display.monitor[_n_]`. `osi.display` class holds data on every active monitor on the system, so this list should be checked first if dealing with multiple monitors. Usually osi.display.monitor[0] is always present (usually...).

* `const char *name` - Specify a name for the window. Program name, or if a secondary window, any name that will describe the window. This name will be used in the window title bar. The string format is UTF-8 (all strings are)

* `int dx, int dy` - Specify the window size. `dx` is the width and `dy` is the height. If the specified mode is 3 or 4, these parameters will be ignored. See more on `mode` parameter.

* `int8 mode` - Specify the window mode or type:
* MODE 1: Windowed - _dx_ and _dy_ will hold the window size. This is a normal window that can be resized & everything.
* MODE 2: Fullscreen - _dx_ and _dy_ will hold the requested **monitor resolution**. The monitor **will** change resolution in case it is not already in the specified size. If using multiple windows on multiple monitors, OSi will try to rearrange all the monitors after the resolution changes, but OSi is **not** Windows XP control panel or something similar, so there _is_ the option to change different monitors resolutions, but if the user has arranged 7 monitors in a flower shape, for example, there is no way to be sure that OSi's rearranging algorithm (which is a simple one) will satisfy the user.
* MODE 3: Fullscreen window - this mode should be the most used type of window. It creates the window on the specified monitor, using the current monitor resolution. _dx_ and _dy_ are **ignored** as no resolution change will happen. Taskbars on all operating systems will be hidden, and the window will act like in MODE 2.
* MODE 4: Fullscreen window on all monitors. Selecting this mode, will create the window, spanning it on all available monitors with the largest possible size. Parameters _dx_ and _dy_ will be **ignored** as the window size will be auto-computed. On systems with only 1 graphics card, this might be a faster/easier way to draw on multiple monitors than creating multiple windows on each monitor, but the latter is a viable option too.

* `int16 freq` - Frequency of the monitor. By default is 0, meaning, the default frequency will be used. If no _default_ exists on a specific operating system, 60Hz will be tried, then 59Hz. If these 2 frequencies are not available, the first frequency in display.monitor[_n_] will be used. If there is a specified frequency, OSi will try to change the monitor resolution to match it.
