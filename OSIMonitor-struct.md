 This array holds data on each monitor on the system.

### Usage examples

This first example will print monitor 0's current and all resolutions and frequencies that it supports

    osi.display.populate(&osi);
    printf("Monitor 0 current resolution: %dx%d\n", osi.display.monitor[0].dx, osi.display.monitor[0].dy);
    printf("Monitor 0 possible resolutions:\n");
    for(short a= 0; a< osi.display.monitor[0].nrRes; a++) {
      printf(" %dx%d", osi.display.monitor[0].res[a].dx, osi.display.monitor[0].res[a].dy);
      for(short b= 0; b< osi.display.monitor[0].res[a].nrFreq; b++)
        printf(" %dHz", osi.display.monitor[0].res[a].freq[b]);
      printf("\n");
    }

The next example will make a resolution change, wait for a keypress, and change back to the original resolution

    osi.display.populate(&osi); //note: you don't have to call this function every time
    
    osi.diplay.changeRes(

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
  