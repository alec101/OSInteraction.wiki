Overview
========

class Joystick {
  friend class Input;
  friend class OSInteraction;
public:
  
// CONFIGURATION
  
  short mode;                      // [MODE0]: disabled, can check against this
                                   // [MODE1]: OS native
                                   // [MODE2]: win(directinput) / linux(n/a) / mac(n/a)
                                   // [MODE3]: win(xinput)      / linux(n/a) / mac(n/a)
  string name;                    /// joystick name (product name)
  short maxButtons;               /// nr of buttons the gameWheel has
  bool active;                    /// this variable must be set from the program; if it's not true, there won't be reads from the stick

// AXIS
  
  long x, y;                      /// main stick x and y axis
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