### Overview
  This class handles everything about the mouse HID. It needs a call to Input::init() (in.init()) after primary window creation. By default, it's internal variables are autoupdated by operating system events (or messages). There are more modes in which the mouse variables can be updated, but they will not work on every operating system. Check Mouse::mode for further info. 

