OSIDisplay holds data on every monitor connected to the system: every resolution size, every frequency each monitor supports, the number of monitors and most importantly osi.display.changeRes() function, which handles monitor resolution changes.

###OSIDisplay members:
* [_void populate()_](https://github.com/alec101/OSInteraction/wiki/OSIDisplay::populate()) - This is one of the most important functions in OSi. It **must** be called at program start, before any window creation or resolution change request. osi.display.poplate() will scan each monitor that is connected to the system for all the data that can be gathered on them, storing everything in OSIDisplay's various variables.

* _short nrMonitors_ - The number of monitors found on the system. osi.display.monitor[] array size depends on this number. Use this variable, but **do not change it**.

* _short vx0, vy0, vdx, vdy_ - The size of the virtual desktop. _vdx_ is the width and _vdy_ the height. _vx0_ and _vy0_ are leftmost and bottommost points of the virtual desktop. Every monitor position is inside the virtual desktop boundaries.

* _OSIMonitor *monitor array_ - All the monitor data is stored in this array of OSIMonitor structs. The size of the array is osi.display.nrMonitors. Check [OSIDisplay::OSIMonitor struct](https://github.com/alec101/OSInteraction/wiki/OSIMonitor-struct) for description on each member.

* _OSIMonitor *primary_ - This will point to the OSIMonitor that is the primary monitor (usually the monitor that is on position 0x, 0y)

* [_bool changeRes(..)_](https://github.com/alec101/OSInteraction/wiki/OSIDisplay::changeRes(..)-Resolution-change-functions#bool-changeresosiwindow-w-osimonitor-m-short-dx-short-dy-int8-bpp-short-freq-0) - Handles monitor resolution changes. check [OSIDisplay::changeRes() page]. Click on name for more info.

* [_void restoreRes(..)_](https://github.com/alec101/OSInteraction/wiki/OSIDisplay::changeRes(..)-Resolution-change-functions#void-restoreresosiwindow-w-osimonitor-m) - Restores a monitor resolution to it's initial state (before program start). Click on name for more info.

* [_void restoreAllRes()_](https://github.com/alec101/OSInteraction/wiki/OSIDisplay::changeRes(..)-Resolution-change-functions#void-restoreallres) - Restores all monitors to their initial state (before program start). Click on name for more info.

* [_bool changePrimary(..)_](https://github.com/alec101/OSInteraction/wiki/OSIDisplay::changeRes(..)-Resolution-change-functions#bool-changeprimaryshort-dx-short-dy-int8-bpp-short-freq-0) - Changes resolution of the primary monitor. Click on name for more info.

* [_void restorePrimary()_](https://github.com/alec101/OSInteraction/wiki/OSIDisplay::changeRes(..)-Resolution-change-functions#void-restoreprimary) - Restores primary monitor to it's initial resolution.
