  This class handles the keyboard HID. The keyboard can be 'read' using multiple methods. The default method is to listen for OS messages/events. This method works on every operating system. Other methods are available, but they work only on specific systems, and they still rely on some operating system events to update everything.

##Usage examples
  Simple check to see if a key is being pressed:

    if(in.k.key[in.Kv.space])
      printf("space is being pressed \n");

  Next example checks if space key is being held for more than 1 second. osi.present holds the current system time in nanoseconds, in.k.keyTime is in milliseconds, therefore present must be multiplied by 1000000. The difference between the two will tell the amount of time the key is being pressed:

    if((osi.present* 1000000- in.k.keyTime[in.Kv.space])> 1000)
      printf("space is being held down for more than 1 second");

  This example will print each character typed at the keyboard, and if the escape key is pressed, it will exit the program:

    ulong u;

    while(1) {
      osi.checkMsg();
      if(in.key[in.Kv.esc])
        osi.exit(0);
      
      u= in.getChar();
      if(u)
        printf("%lc", (wchar_t)c);   // prints the unicode character
      // as a note: in.k.charTyped.nrNodes holds the number of characters
      // that were pressed (there can be many waiting in the buffer).
      // Calling in.getChar() until it returns 0 is a way to get them all in 1 go.
    }

There are 2 more examples for in.k.lastKey[] at the end of the page

##Class Members
`short mode` - It holds the mode in which the class functions/ updates it's internal vals. The mode **is set using `in.init(..)` function**. The first argument is the mouse mode, the second the keyboard mode. In **mode 1**, the class updates using system events/messages. This the default mode, and it works on every OS. In **mode 2**, `in.k.update()` must be called in a loop to update the keyboard. This mode is available in Windows only, and it is still dependable on some system events/messages. **Mode 3** uses Direct Input to update. It needs `in.k.update()` to be called in a loop. This works only in windows, of course. 
  
`void update()` - This function is used **only** when the class functions in mode 2 & 3. It must be called in a main loop, to update keyboard key values & everything else.

`uchar *key` - An array of 256 bytes, each byte represents a key state. Non zero is pressed, zero is not pressed. To know which key is which, use the `in.Kv` structure. `in.k.key[in.Kv.esc]` is the escape key, for example.

`uint64 keyTime[256]` - Holds the time when each key started to be pressed. Use the in.Kv struct to know which key is which (ex: `in.k.keyTime[in.Kv.space]` is the space key)

`uchar *keyPrev` - An array identical to _key_ array that holds the previous key states (before in.update() was called)

`bool capsLock, scrollLock, numLock` - They hold the 3 toggle locks state. _There are other locks on some keyboards, that are not implemented atm_ 
  
`struct osiKeyLog keyLog[]` - This is a history of keys that were pressed. It holds every needed variable:
* `int code` - The key number (in.Kv struct holds each key code)
* `bool checked` - This is a utility flag. It is set initially to false. The programmer uses it how he sees fit - set it to true when it is 'read'. This checked variable is **also updated** to false when the key is **released**.
* `uint64 timeDown, timeUp, timeDT` - The times when the key was pressed (`timeDown`), when it was depressed (`timeUp`) and the delta time (`timeDT`)- the difference between the two. If `timeUp` is 0, the key is **still pressed**. `checked` variable will be updated to false when the key will be depressed.
    


`uint32_t getChar()` - It returns a unicode character that was typed. Call this function multiple times, until it returns `0`, as there may be more than 1 character in the buffer. It will auto-delete characters that stay longer in buffer than 1 second. Use `in.k.clearTypedBuffer()` to clear the buffer: when switching focus to a input box, for example, so, only new characters that are typed are returned. The number of characters that are in the buffer is being held in `in.k.charTyped.nrNodes'. `charTyped` is a chain-list that is used internally,  which holds all typed characters, so try only to read from it if needed.

`uint32_t getManip()` - Same kind of function as `getChar()` but it returns only 'string manipulation' special characters: copy/cut/paste/arrow keys/selection change, etc. The full list is in `OSchar.h`. Using these special characters or key combos, the current cursor position can be changed in a input box, or text can be selected and selection can be changed, usually everything that a text input box or editor window would need. Call this function multiple times until it returns 0, as there might be multiple manip-chars in buffer. Call `clearTypedBuffer()` to make clear the buffer - useful when changing to a new text input box or something similar. `manipTyped.nrNodes` holds the number of manip-chars that are in the buffer, that are waiting to be returned using `getManip()`. `manipTyped` is a chain-list that is used internally. Try not to modify it.

`void clearTypedBuffer()` - Clears all character buffers, both `charTyped` and `manipTyped` (check `getChar()` and `getManip()` for more info)
  
`void resetButtons()` - resets every buffer the Keyboard class has, every key log data, typed characters, everything. It is used when application loses focus, so when it regains focus the Keyboard class functions correctly.

`bool grab()` - It is used to gain exclusive control of the keyboard, in some modes (eg DirectInput). Usually it is called automatically when application gains focus. 

`bool ungrab()` - Used to 'ungrab' the keyboard exclusive control. Mainly used with DirectInput. It is called when the application loses focus.

`void updateLocks()` - Updates all the keyboard locks (capslock, numock, scrolllock). Auto-called by system event handler, but can be called when manually updating the keyboard.

## Example to show the potential of keyLog[]

    if(in.k.key[in.Kv.e])               // if 'E' key is being pressed
      if(in.k.keyLog[0].code== in.Kv.w)   // if previous key pressed was 'W' key
        if(in.k.keyLog[1].code== in.Kv.q) // if previous key after that was 'Q' key
          printf("WE GOT A QWE COMBOOOO!!");

## keyLog[] example 2:
    // if D key is pressed
    if(in.k.key[in.Kv.d]) {

      // if S key was pressed before D and the time between them is under 1 second
      if(in.k.keyLog[0].code== in.Kv.s && (in.k.keyTime[in.Kv.d]- in.k.keyLog[0].timeDown< 1000)) {

        // if A key was pressed before S and the time between them is under 1 second
        if(in.k.keyLog[1].code== in.Kv.a && (in.k.keyLog[0].timeDown- in.k.keyLog[1].timeDown< 1000)) {
          printf("ASD COMBOOOO!!!, but the time between the key presses is under 1 second!\n");
          printf("so the Mortally Kombatly combo is a valid combo!!!\n");
        }
      }
    }
