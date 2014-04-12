  OSInteraction was created with simplicity / speed / small code as the main 'driving' forces. The next code example will demonstrate this:

    #include "../OSInteraction/source/pch.h"

    int main() {
    
      osi.display.populate(&osi);
      osi.createGLWindow(&osi.win[0], &osi.display.monitor[0], "Win 0", 400, 400, 32, 1);
      in.init();
    
      while(1) {
        osi.checkMSG();
        in.update();
    
        if(in.k.key[in.Kv.esc])
          break;
      }
    }

  This code should compile (if all libraries are linked correctly) just as it is.

Let's analyze each line:
`#include "../OSInteraction/source/pch.h"` - will include every header needed by osi
