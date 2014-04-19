  Sets the OpenGL renderer (or context) to draw on specified window. Can be set to NULL to clear any currently assigned renderer - any call to OpenGL functions will not work anymore.

* _OSIWindow *w_ - The window that will be the focus of OpenGL. Each window is assigned renderer (context) when it's created. It is a WIP to automate just 1 renderer per graphics card.
