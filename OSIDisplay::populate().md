 This function is auto-called by the osinteraction constructor. It fills or 'populates' every variable in osi.display class. It basically scans for all monitors on the system. This function can be called multiple times to rescan everything.

 Every monitor resolution size is sorted by size, same with frequencies each resolution size supports.

 Under the hood:

* [Windows] - Uses EnumDisplaySettings & EnumDisplayDevices functions. The hard part is to sort all the mess these functions return.

* [Linux] - Uses Xrandr extension, and Xinerama just for monitors IDs (This should be a simple thing for Xrandr but they forgot i guess...)

* [Mac] - Uses quartz api functions.