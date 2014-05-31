 This array holds data on each monitor on the system.

###struct OSIMonitor members
* _string name_ - The name or the description of the monitor (whatever can be found on each operating system).
* _int x0, y0_ - Monitor position on the virtual desktop.
* _int dx, dy_ - Current resolution size in pixels.
* _bool primary_ - If it is the primary monitor (should be the monitor that is on position 0, 0)
* _short nrRes_ - The number of resolution sizes that the monitor supports;
* _OSIResolution *res_ - Array with all resolution sizes the monitor supports.
* _bool inOriginal_ - If the monitor is in it's original resolution.
* _OSIResolution original_ - The original resolution of the monitor - the one that is at program start.
* _OSIResolution progRes_ - If changing to a new resolution, progRes will hold the new or 'program' resolution.

original & progRes are used to detect a resolution change, and ignore multiple resolution changes if already in requested resolution

###struct OSIResolution
* _int dx, dy_ - resolution size
* _int nrFreq_ - the number of frequencies that are supported by this resolution size
* _short *freq_ - array with all frequencies that this resolution supports.
  
 The number of bits per pixel is ignored atm. 32 bpp is used by default, and 16bpp might not be implemented at all.
  