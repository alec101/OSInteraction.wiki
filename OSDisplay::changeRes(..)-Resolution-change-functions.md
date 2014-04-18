#bool changeRes(OSIWindow *w, OSIMonitor *m, short dx, short dy, int8 bpp, short freq= 0)
  Changes resolution for specified monitor.
* _OSIWindow *w_ - The window that is on that monitor.
* _OSIMonitor *m_ - Specify a monitor to change resolution. One of the monitors from osi.display.monitor[] array.
* _short dx, dy_ - The new resolution size. It should be a resolution that the monitor supports. Every resolution that a monitor supports is found in osi.display.monitor[_m_].res[_n_]. 

 change specific monitor resolution (this is actually the main resolution change func)
  

#void restoreRes(OSIWindow *w, OSIMonitor *m)
   /// restores original resolution of a specific monitor
  

#void restoreAllRes()
/// restores all original resolutions
  
  //primary monitor; use these for sigle monitor resolution change
  
#bool changePrimary(short dx, short dy, int8 bpp, short freq= 0)
      /// change primary display& primary monitor resolution (calls changeRes, nothing more)
 
#void restorePrimary()

