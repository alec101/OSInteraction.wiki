  This class handles the keyboard HID. The keyboard can be 'read' using multiple methods. The default method is to listen for OS messages/events. This method works on every operating system. Other methods are available, but they work only on specific systems, and they still rely on some operating system events to update everything.

##Class Members
`short mode` - It holds the mode in which the class functions/ updates it's internal vals. The mode **is set using `in.init(..)**` function. The first argument is the mouse mode, the second the keyboard mode. In **mode 1**, the class updates using system events/messages. This the default mode, and it works on every OS. In **mode 2**, `in.k.update()` must be called in a loop to update the keyboard. This mode is available in Windows only, and it is still dependable on some system events/messages. **Mode 3** uses Direct Input to update. It needs `in.k.update()` to be called in a loop. This works only in windows, of course. 
  
`void update()` - This function is used **only** when the class functions in mode 2 & 3. It must be called in a main loop, to update keyboard key values & everything else.

`uchar *key` - An array of 256 bytes, each byte represents a key state. Non zero is pressed, zero is not pressed. To know which key is which, use the `in.Kv` structure. `in.k.key[in.Kv.esc]` is the escape key, for example.

`uint64 keyTime[256]` - Holds the time when each key started to be pressed. Use the in.Kv struct to know which key is which (ex: `in.k.keyTime[in.Kv.space]` is the space key)

`uchar *lastCheck` - An array identical to _key_ array that holds the old key states (before the update)

`bool capsLock, scrollLock, numLock` - They hold the 3 toggle locks state. _There are other locks on some keyboards, that are not implemented atm_ 
  
`struct KeyPressed lastKey[]` - This is a history of keys that were pressed. It holds every needed variable:
* `int code` - The key number (in.Kv struct holds each key code)
* `bool checked` - This is a utility flag. It is set initially to false. The programmer uses it how he sees fit - set it to true when it is 'read'. This checked variable is **also updated** to false when the key is **released**.
* `uint64 timeDown, timeUp, timeDT` - The times when the key was pressed (`timeDown`), when it was depressed (`timeUp`) and the delta time (`timeDT`)- the difference between the two. If `timeUp` is 0, the key is **still pressed**. `checked` variable will be updated to false when the key will be depressed.
    
    KeyPressed(const KeyPressed &o): code(o.code), checked(o.checked), timeDown(o.timeDown), timeUp(o.timeUp), timeDT(o.timeDT) {};
    KeyPressed(): code(0), checked(false), timeDown(0), timeUp(0), timeDT(0) {}
  }lastKey[MAX_KEYS_LOGGED];     /// history of keys pressed - using this history, it is possible to make a Mortal Kombat combo check - like game (it has every needed variable & time for each key press&release)

// character input/ character manipulation keys (enter/arrows/del/etc)
  class chTyped:public segData {/// uses the segment chainlist class(segList.cpp/h), check constructor in Keyboard()
  public:
    ulong c;                    /// character typed (unicode); call getChar() to get the first character typed (it removes it from the list too)
    uint64 time;                /// time when the character was typed
  };

  /// in charTyped.nrNodes / manipTyped.nrNodes is the nr of chars waiting to be processed (they get auto-del after 1-2 secs if not processed)
  segList charTyped;            /// list with chars typed. charTyped::nrNodes has nr of chars waiting to be 'read'. dimensions: [size:32, unitsize sizeof(chTyped)];
  segList manipTyped;           /// list with string manip chars (arrow keys, backspace, del, enter, etc)

  /// the main functions to call to get a char / string manip char
  ulong getChar();              /// returns a character typed @ keyboard or null if nothing is typed. (call it until it returns 0, or for each charTyped.nrNodes)
  ulong getManip();             /// returns a str manip key press. (call it until it returns 0, or for each manipTyped.nrNodes)
  void clearTypedBuffer();      /// clears all character buffers, ususally called when switching to a new/ existing input box / control
  
// useful functions
  void resetButtons();          /// call after losing program focus / need to reset all keys / fixes history of pressed keys too (lastkey[])
  bool aquire();                /// call after gaining focus (alt-tab...)
  bool unaquire();              /// call after losing focus (alt-tab...)
  void updateLocks();           /// updates all the locks (caps, num, scroll) - autocalled by system event handler, but can be called when manually updating keyboard
  // <<< ON SOME KEYBOARDS THIS MUST BE UPDATED TO HANDLE SPECIAL LOCK KEYS >>>
  