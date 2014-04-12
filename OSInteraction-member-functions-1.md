bool checkMSG()
--------------
 This is one of the most important functions that must be called in the main program loop, or in a separate thread that does something similar, in order to **check and manage all system messages**.

 This function, also updates [osi.present](https://github.com/alec101/OSInteraction/wiki/OSInteraction::present-&-OSInteraction::eventTime) variable, that holds current time in nanoseconds since system start.

 Under the hood:
* [WINDOWS] - checks if there are messages from windows and calls processMSG(..) if there are. processMSG is a windows specific function that handles ALL windows messages; it is located in OSInteraction.cpp
* [LINUX] - calls OSInteraction::processMSG(), which is a linux specific function that checks for xwindow events and handles all of them; it is located in OSInteraction.cpp
* [MAC] - calls processMSG(), which is a OSX specific function that checks for events sent by the system, and handles all of then it is located in OScocoa.mm, as it uses some Objective-C calls (unavoidable, unfortunately)
 
