###class osiWindow / osi.win[].

 This subclass holds every characteristics of an OpenGL window. There is an array of 64 osiWindow classes in osi. Any of these osiWindows can be used to create a oGL window.

The first window that is created is auto-set to be the primary program window. `osi.primWin` will point to this primary window, once it is created


###osiWindow class members

* `str8 name` - Name of the window. It will be displayed in the title bar and task bar of the operating system. This name will be updated when osi.createGLwindow() will be called.

* `bool isCreated` - When _true_, the window has been created using osi.createGLwindow(); when _false_, the window is not in use at all.

* `bool hasFocus` - When _true_, the window has input focus. Not many uses atm

* `int x0, y0` - Window position. [0, 0] is bottom left of the virtual, same as in OpenGL. Positive axis in OSi are always  up + right

* `short dx, dy` - Width (dx) and height (dy) of the window. If the window is a fullscreen [MODE 2] or [MODE 3] window, these vars will be the same as the monitor resolution size the window is drawn on. In [MODE 4] these will be the size of the whole virtual desktop (combined size of all the monitors sizes). In [MODE 1] these will hold the window size.

* `short freq` - Same as the monitor frequency the window is on.

* `int8 mode` - The type or mode of the window: **[MODE 1]** normal, resizable window. **[MODE 2]** fullscreen; **[MODE 3]** windowed fullscreen - in this mode, the monitor resolution will not be changed and alt-tabbing is instant; **[MODE 4]** full virtual desktop - the window will span on the whole virtual desktop. Monitor resolutions are not changed in this mode, alt-tabbing is instant.

* `osiMonitor *monitor` - Points to the monitor this window is drawn on. It is updated when osi.createGLwindow is called.

###Functions

* `void setName(const char *)` - Set's the window's title. Only UTF-8 strings are accepted
* `bool setIcon(const char *)` - Sets the window icon from the specified filename (png/tga so far). In linux, icon must be set before the window is shown.
* `void show()` - Show the window (default it is shown).
* `void hide()` - Hide the window
* `void move(int x, int y)` - Move the window to a virtual desktop position (bottom-left is 0,0).
* `void resize(int dx, int dy)` - Resize the window.

