###bool changeRes(OSIWindow *w, OSIMonitor *m, short dx, short dy, int8 bpp, short freq= 0)
  Changes resolution for specified monitor. 
* _OSIWindow *w_ - The window that is on that monitor.
* _OSIMonitor *m_ - Specify a monitor to change resolution. One of the monitors from osi.display.monitor[] array.
* _short dx, dy_ - The new resolution size. It should be a resolution that the monitor supports. Every resolution that a monitor supports is found in osi.display.monitor[_m_].res[_n_]. 
* _int8 bpp_ - Specify a new bits per pixel. This variable might go away, as 16bpp is a rare thing to choose.
* _short freq_ - Specify a new monitor frequency. By default, 0, means monitor default or changeRes() will try 60Hz, then 59Hz; if neither of these 2 frequencies is supported by the monitor, it will choose the first frequency in the list.

If the selected resolution is a new resolution, changeRes() will update osi.display.monitor[].**progRes** resolution with the new resolution. If the selected resolution is the monitor's original resolution, osi.display.monitor[].**inOriginal** will be set to *true*.

###void restoreRes(OSIWindow *w, OSIMonitor *m)
 Restores specified monitor to it's original resolution.
* _OSIWindow *w_ - The window that is tied to the monitor.
* _OSIMonitor *m_ - The monitor that must change resolution. One of the monitors from osi.display.monitor[] array.
  

###void restoreAllRes()
 Restores all monitors on the system to their original resolution (if they have been changed). It calls restoreRes() for each monitor.
  
###bool changePrimary(short dx, short dy, int8 bpp, short freq= 0)
 Change resolution for the primary monitor. It calls changeRes() with the specified values, for osi.primWin and osi.display.monitor[] that has **isPrimary** set to true.
 
###void restorePrimary()
 Restores the primary monitor to original resolution.
