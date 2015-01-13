###class osiWindow / osi.win[].
!!!!!!!!!!!!!!OUTDATED !!!!!!!!!!! primWin pointer in osi, points to the primary window, that can be any osiWindow
 This subclass holds every characteristics of an OpenGL window. There is an array of 64 osiWindow classes in osi. Any of these windows can be used to create a oGL window.

The first window that is created is auto-set to be the primary program window. 'osi.primWin' will point to this primary window, once it is created


###OSIWindow class members

* _str8 name_ - Name of the window. It will be displayed in the title bar and task bar of the operating system. This name will be updated when osi.createGLwindow() will be called.

* _bool isCreated_ - When _true_, the window has been created using osi.createGLwindow(); when _false_, the window is not in use at all.

* _bool hasFocus_ - When _true_, the window has input focus. Not many uses atm

* _int x0, y0_ - Window position. [0, 0] is bottom left of the virtual, same as in OpenGL. Positive axis in OSi are always  up + right

* _short dx, dy_ - Width (dx) and height (dy) of the window. If the window is a fullscreen [MODE 2] or [MODE 3] window, these vars will be the same as the monitor resolution size the window is drawn on. In [MODE 4] these will be the size of the whole virtual desktop (combined size of all the monitors sizes). In [MODE 1] these will hold the window size.

* _int8 bpp_ - The number of bits per pixel OpenGL uses when drawing on this window. This might be scraped and only 32bpp will be used, because 16bpp is rapidly losing ground, if used at all.

* _short freq_ - Same as the monitor frequency the window is on.

* _int8 mode_ - The type or mode of the window: **[MODE 1]** normal, resizable window. **[MODE 2]** fullscreen; **[MODE 3]** windowed fullscreen - in this mode, the monitor resolution will not be changed and alt-tabbing is instant; **[MODE 4]** full virtual desktop - the window will span on the whole virtual desktop. Monitor resolutions are not changed in this mode, alt-tabbing is instant.

* _OSIMonitor *monitor_ - Points to the monitor this window is drawn on. It is updated when osi.createGLwindow is called.

