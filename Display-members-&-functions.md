## osiDisplay member variables
* [`int16 nrMonitors`](https://github.com/alec101/OSInteraction/wiki/Display-members-&-functions#short-nrmonitors)
* [`int16 vx0, vy0, vdx, vdy`](https://github.com/alec101/OSInteraction/wiki/Display-members-&-functions#short-vx0-vy0-vdx-vdy)
* [`osiMonitor *monitor array`](https://github.com/alec101/OSInteraction/wiki/Display-members-&-functions#osimonitor-monitor-array)
* [`osiMonitor *primary` pointer](https://github.com/alec101/OSInteraction/wiki/Display-members-&-functions#osimonitor-primary)

## osiDisplay functions
* [`void populate()`](https://github.com/alec101/OSInteraction/wiki/Display-members-&-functions#void-populate)
* [`bool changeRes(osiMonitor *m, int16 dx, int16 dy, int16 freq= 0)`](https://github.com/alec101/OSInteraction/wiki/Display-members-&-functions#bool-changeresosimonitor-m-int16-dx-int16-dy-int16-freq-0)
* [`void restoreRes(osiMonitor *m)`](https://github.com/alec101/OSInteraction/wiki/Display-members-&-functions#void-restoreresosimonitor-m)
* [`void restoreAllRes()`](https://github.com/alec101/OSInteraction/wiki/Display-members-&-functions#void-restoreallres)
* [`bool changePrimary(int16 dx, int16 dy, int16 freq= 0)`](https://github.com/alec101/OSInteraction/wiki/Display-members-&-functions#bool-changeprimaryint16-dx-int16-dy-int16-freq-0)
* [`void restorePrimary()`](https://github.com/alec101/OSInteraction/wiki/Display-members-&-functions#void-restoreprimary)


## osiDisplay member variables

-
### `short nrMonitors`
The number of monitors found on the system. osi.display.monitor[] array size depends on this number. Use this variable, but **do not change it**.

-
### `short vx0, vy0, vdx, vdy`
The size of the virtual desktop. _vdx_ is the width and _vdy_ the height. _vx0_ and _vy0_ are leftmost and bottommost points of the virtual desktop. Every monitor position is inside the virtual desktop boundaries.

-
### `osiMonitor *monitor array`
All the monitor data is stored in this array of OSIMonitor structs. The size of the array is osi.display.nrMonitors. Check [osiDisplay::osiIMonitor class](https://github.com/alec101/OSInteraction/wiki/Display::Monitor-class) for description on each member.

-
### `osiMonitor *primary`
This will point to the osiMonitor that is the primary monitor (usually the monitor that is on position 0x, 0y)


-
-
## osiDisplay functions

### `void populate()`
This function is auto-called by the osinteraction constructor. It fills or 'populates' every variable in osi.display class. It basically scans for all monitors on the system. This function can be called multiple times to rescan everything.

Every monitor resolution size is sorted by size, same with frequencies each resolution size supports.

Under the hood:

* [Windows] - Uses EnumDisplaySettings & EnumDisplayDevices functions. The hard part is to sort all the mess these functions return.

* [Linux] - Uses Xrandr extension, and Xinerama just for monitors IDs (This should be a simple thing for Xrandr but they forgot i guess...)

* [Mac] - Uses quartz api functions.

-
### `bool changeRes(osiMonitor *m, int16 dx, int16 dy, int16 freq= 0)`
Changes resolution for specified monitor. 
* `osiMonitor *m` - Specify a monitor to change resolution. One of the monitors from osi.display.monitor[] array.
* `int16 dx, dy` - The new resolution size. It should be a resolution that the monitor supports. Every resolution that a monitor supports is found in osi.display.monitor[_m_].res[_n_]. 
* `int16 freq` - Specify a new monitor frequency. By default, 0, means monitor default or changeRes() will try 60Hz, then 59Hz; if neither of these 2 frequencies is supported by the monitor, it will choose the first frequency in the list.

If the selected resolution is a new resolution, changeRes() will update osi.display.monitor[].**progRes** resolution with the new resolution. If the selected resolution is the monitor's original resolution, osi.display.monitor[].**inOriginal** will be set to *true*.

-
### `void restoreRes(osiMonitor *m)`
 Restores specified monitor to it's original resolution.
* `osiMonitor *m` - The monitor that must change resolution. One of the monitors from osi.display.monitor[] array.
  
-
### `void restoreAllRes()`
Restores all monitors on the system to their original resolution (if they have been changed). It calls restoreRes() for each monitor.

-
### `bool changePrimary(int16 dx, int16 dy, int16 freq= 0)`
Change resolution for the primary monitor. It calls changeRes() with the specified values, for osi.primWin and osi.display.monitor[] that has **isPrimary** set to true.

-
### `void restorePrimary()`
Restores the primary monitor to original resolution.

