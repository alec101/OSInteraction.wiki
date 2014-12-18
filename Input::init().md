Overview
--------

This function **must** be called **after a main window was created**. It initializes all the HIDs and drivers that Input class uses. By default, the mouse mode and keyboard mode are set to be updated using system events, or messages. This mode is the only mode that works on all operating systems.

To initialize the mouse and keyboard to use a different driver / way to update their internal values, call `in.init(_n_, _n_)` using different values for first and second parameter (first is mouse and second keyboard). Check [Mouse class](https://github.com/alec101/OSInteraction/wiki/Input::Mouse-class) and [Keyboard class](https://github.com/alec101/OSInteraction/wiki/Input::Keyboard-class) for further info on their modes.

Under Windows, this function initializes Direct Input, as it needs some function calls to start-up. Also, if using Direct Input, a primary window MUST BE CREATED BEFORE calling in.init() as Direct Input 'aquires' mouse/keyboard for specific windows

Under Mac, init() starts-up the API that handles all the HIDs.


