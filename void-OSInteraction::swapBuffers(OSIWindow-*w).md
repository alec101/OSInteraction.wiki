  Swaps the front and back buffers of the specified window. This function has different names and parameters under each operating system, therefore it is handled by OSi.

* _OSIWindow *w_ - The window that will swap buffers.

### void OSInteraction::swapPrimaryBuffers()
  Swaps front and back buffers of the primary window (osi.win[0] or osi.primWin). Calls osi.swapBuffers(osi.primWin).