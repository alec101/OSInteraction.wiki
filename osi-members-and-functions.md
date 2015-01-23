LIST GOES HERE for functions, to link to this page, maybe link to top, too


###bool checkMSG()
 This is one of the most important functions that must be called in the main program loop, or in a separate thread that does something similar, in order to **check and manage all system messages / events**.

 Calling checkMSG() **updates mouse & keyboard** data (keys pressed, mouse position, everything) when in mode 1 (default).  

 This function, also updates [osi.present](https://github.com/alec101/OSInteraction/wiki/OSInteraction::present-&-OSInteraction::eventTime) variable, that holds current time in nanoseconds since system start.

 

 Returns true if successful (this might change to void, as there is not much that can go wrong)

 Under the hood:
* [WINDOWS] - checks if there are messages from windows and calls processMSG(..) if there are. processMSG is a windows specific function that handles ALL windows messages; it is located in OSInteraction.cpp
* [LINUX] - calls OSInteraction::processMSG(), which is a linux specific function that checks for xwindow events and handles all of them; it is located in OSInteraction.cpp
* [MAC] - calls processMSG(), which is a OSX specific function that checks for events sent by the system, and handles all of then it is located in OScocoa.mm, as it uses some Objective-C calls (unavoidable, unfortunately)

###void startThread(void (void *func))
 WIP - only windows variant works ATM


###void setProgramIcon(string file)
  Sets the program icon. This function must be called before any window is created. There's the option to set the window icon with osiWindow::setIcon(fileName) function too, for each window, after it's created. The only supported image files are PNG and TGA (atm), with internal formats RGB 24bit or RGBA 32bit.


###void getNanosecs(uint64 *out) / void getMicrosecs(uint64 *out) / void getMillisecs(uint64 *out)
  These functions return current time in nanoseconds / microseconds / milliseconds, since system start. Very fast / precise functions.

 Under the hood:
* [WINDOWS] - it's using QurerryPerformance func (No, it is not unsafe, it has been patched some years ago - do some research)
* [LINUX] - using clock_gettime. the CLOCK_MONOTONIC timer.
* [MAC] - using mach.h


###void exit(int retVal)
  Basically the normal exit(int) function, but on some operating systems it is named differently, so calling this function will make life easier


