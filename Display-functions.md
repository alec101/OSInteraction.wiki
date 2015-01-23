###void populate()

 This function is auto-called by the osinteraction constructor. It fills or 'populates' every variable in osi.display class. It basically scans for all monitors on the system. This function can be called multiple times to rescan everything.

 Every monitor resolution size is sorted by size, same with frequencies each resolution size supports.

 Under the hood:

* [Windows] - Uses EnumDisplaySettings & EnumDisplayDevices functions. The hard part is to sort all the mess these functions return.

* [Linux] - Uses Xrandr extension, and Xinerama just for monitors IDs (This should be a simple thing for Xrandr but they forgot i guess...)

* [Mac] - Uses quartz api functions.



###bool changeRes(osiMonitor *m, int16 dx, int16 dy, int16 freq= 0)
  Changes resolution for specified monitor. 
* _OSIMonitor *m_ - Specify a monitor to change resolution. One of the monitors from osi.display.monitor[] array.
* _short dx, dy_ - The new resolution size. It should be a resolution that the monitor supports. Every resolution that a monitor supports is found in osi.display.monitor[_m_].res[_n_]. 
* _short freq_ - Specify a new monitor frequency. By default, 0, means monitor default or changeRes() will try 60Hz, then 59Hz; if neither of these 2 frequencies is supported by the monitor, it will choose the first frequency in the list.

If the selected resolution is a new resolution, changeRes() will update osi.display.monitor[].**progRes** resolution with the new resolution. If the selected resolution is the monitor's original resolution, osi.display.monitor[].**inOriginal** will be set to *true*.

###void restoreRes(osiMonitor *m)
 Restores specified monitor to it's original resolution.
* _osiMonitor *m_ - The monitor that must change resolution. One of the monitors from osi.display.monitor[] array.
  

###void restoreAllRes()
 Restores all monitors on the system to their original resolution (if they have been changed). It calls restoreRes() for each monitor.
  
###bool changePrimary(short dx, short dy, short freq= 0)
 Change resolution for the primary monitor. It calls changeRes() with the specified values, for osi.primWin and osi.display.monitor[] that has **isPrimary** set to true.
 
###void restorePrimary()
 Restores the primary monitor to original resolution.
