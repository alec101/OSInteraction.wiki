###createGLwindow(OSIWindow *w, OSIMonitor *m, string name, int dx, int dy, int8 bpp, int8 mode, short freq= 0)
One of the key functions in any program using OSi. It creates an OpenGL window on a specified monitor. The window can be any type and size.

_OSIWindow w_ - Specify a Window class that will hold all the needed data. Any osi.win[_n_] will do, as long as it is not already in use. **A special window is osi.win[0]** which is the **primary window** - this window **has** to be created, and be created first, if multiple windows will be created.

_OSIMonitor *m_ - Specify a monitor from osi.display.monitor[_n_].  Be shure to call **osi.display.populate()** before calling createGLwindow, so osi.display will hold all the data on every monitor on the system.

_string name_ - Specify a name for the window. Program name, or if a secondary window, any name that will describe the window. This name will be used in the window title bar.

_int dx, int dy_ - Specify the window size. _dx_ is the width and _dy_ is the height. If the specified mode is 3 or 4, these parameters will be ignored. See more on _mode_ parameter.

_int8 bpp_ - Specify the bits per pixel OpenGL will use to draw on this window. This parameter might be erased, as 16bpp is not working ATM, and it might be never implemented...

_int8 mode_ - Specify the window mode or type:
1. M