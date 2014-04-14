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

