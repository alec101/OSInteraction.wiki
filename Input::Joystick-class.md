Overview
-------

The Joystick class scans for every joystick it can find on the system and updates it's internal data when a movement on the joystick is made or a button is pressed.

There are 20 total joystick classes in Input class. The first 8 are reserved for system managed joysticks, the next 8 are used for Direct Input compatible joysticks, and the final 4 are used for XInput compatible joysticks. Under Linux and Mac, only the first 8 are used atm, as these systems have no other type drivers, like Windows. 

Input class will report the number of joysticks that were found under each driver, and the program is responsible to 'activate' any of the joysticks (more than 1 can be active). Activating a joystick tells Input class to update it's internal data, so the program can read from `in.j[_n_]` joystick changes.

After a joystick is activated, a call to `in.update()` will update every joystick that is activated (plus the keyboard and mouse, in case they are not in usage mode 1)

The joystick class handles the gamepad and gamewheel classes too, it is up to the program to decide how to use the found HID (human interface device). This way allows for user customization of the device - OSi reports a HID found, it's name, what driver found it, and the user can (if the program was made to allow it) to use the found HID as a joystick or as a gamepad or as a gamewheel.

There are many types of joysticks / gamepads / gamewheels / other devices on the market, this way it should allow for a very wide variety to actually work. Today's games require strict 'x-box 360' pads or something similar, and they will just not even try to search for anything else, or customize the found pad (maybe it's a different model ... maybe has additional buttons...)

Joystick Members
---------------

* `short mode` - The mode this particular joystick is updated, or not, if the mode is 0.

** Mode 0** - The joystick is not in used. Can check against this value to knot if the joystick can be activated. All 20 joysticks in Input class can be in this mode.

** Mode 1** - First 8 Joysticks in Input class (`in.j[0]` - `in.j[7]`). System handled joystick. Under Linux, using `/dev/jsXX`, under Mac using specific a API (there are 2 ways to update a HID under mac, but the other one is _very_ old and very hard to implement), under Windows, winmm uses Direct Input, so mode 1 is disabled atm, as just using joystics that run in mode 2 is plain better.

** Mode 2** - Joysticks 9- 16 (`in.j[8]` - `in.j[15]`). Windows only Direct Input- the other systems don't have a second type of 'driver' to handle joysticks. 

** Mode 3** - Joysticks 17-20 (`in.j[16]` - `in.j[19]`). Windows only XInput. Usually only XBox pads are found using XInput, but who knows what might happen in the future... The option to use the found HID as a Gamewheel or Joystick is avaible.

Both XInput and Direct Input can be used at the same time. Yes, it is possible, do not listen what the lazy companies tell you :)

* `string name` - Joystick name (product name). Just that.
* `short maxButtons` - The number of buttons the joystick has.
* `bool active` - If true, the joystick is being active and updated. Use `in.j[_n_].activate()` to switch it on.
* `long x, y` - Main joystick stick x axis and y axis. Ranges from -32767 to +32767.
  long x2, y2;                    /// second stick x and y axis (these are reserved as i don't think these are used atm)
  long throttle;                  /// 3rd axis usually throttle
  long rudder;                    /// 4th axis usually rudder
  long u, v;                      /// fifth/ sixth axis (reserved, i guess, they might be used by some sticks tho)
  long pov;                       /// POV angle (multiplied by 100, so 35,900(max)= 359 degrees)
  
// BUTTONS state / history / everything
  
  uchar *b;                             /// buttons state
  long bPressure[MAX_JOYSTICK_BUTTONS]; /// heck if k knew this existed... guess no game (that i played) uses it; now it's implemented!
  uint64 bTime[MAX_JOYSTICK_BUTTONS];   /// time @ key started to be pressed
  uchar *lastCheck;                     /// holds what the last time the keys were checked button press info - points to 1 of the buffers
  ButPressed lastBut[MAX_KEYS_LOGGED];  /// history of pressed buttons

// FUNCTIONS

  void activate() { active= true; aquire(); }       /// !! activates stick, signaling to update internal values & grabs exclusive control of stick
  void deactivate() { active= false; unaquire(); }  /// deactivates & ungrabs exclusive control of stick
  
  void resetButtons();            /// clears all button buffers & resets logged buttons (used in case of alt-tab or something similar)
  void aquire();                  /// exclusive control of the device (if possible)
  void unaquire();                /// lose exclusive control of the device
  void update();                  /// MAIN UPDATE FUNC (for every type of stick/pad/wheel) (calling Input::update() calls this too, if stick is active)

  Joystick();
  ~Joystick();
  void delData();

// private data from here on  
private:
  GamePad *_gp;                   /// linked gamepad - each stick has a coresponding gamepad that uses the same 'driver'
  GameWheel *_gw;                 /// linked gamewheel - each stick has a coresponding gamewheel that uses the same 'driver'
  uchar buffer1[MAX_JOYSTICK_BUTTONS], buffer2[MAX_JOYSTICK_BUTTONS];   /// used for the key / lastCheck. buffers are swapped with pointers, so no copying is involved
  inline void swapBuffers();      /// [internal] swaps button buffers
  void log(const ButPressed &);   /// [internal] just puts the last button in the last button-history (it logs imediatly when a button is down)
  
  /// OS specific stuff
  #ifdef OS_WIN
  short id;                        // windows id (THIS MIGHT BE UNIVERSAL)
  #endif /// OS_WIN

  #ifdef USING_DIRECTINPUT         // primary
  friend BOOL CALLBACK diDevCallback(LPCDIDEVICEINSTANCE, LPVOID);
  LPDIRECTINPUTDEVICE8 diDevice;
  //LPCDIDEVICEINSTANCE diID;       /// ID of the device; if a new one is plugged, it will differ from current IDs
  GUID diID;                        /// ID of the device; if a new one is plugged, it will differ from current IDs
  DIJOYSTATE2 diStats;
  #endif /// USING_DIRECTINPUT

  #ifdef USING_XINPUT              // secondary, probly main joysticks are using direct input
  #endif /// USING_XINPUT

  #ifdef OS_LINUX
  int jsFile;                     /// opened /dev/input/jsNNN  file
  short jsID;                     /// /dev/input/jsNNN    NNN= id
  int eventFile;                  /// opened /dev/input/eventNNN eventFile
  short eventID;                  /// /dev/input/eventNNN NNN= eventID
  #endif
  
  #ifdef OS_MAC
  friend void HIDchange(void *, IOReturn, void *, IOHIDValueRef);
  #endif
};