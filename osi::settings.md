Overview
--------

This class, at the moment, is divided between renderer settings and pixel format settings. When a renderer is created, these settings struct is checked and the renderer's parameters and window pixel format are used from it.

If you want different settings for a renderer or window, change these settings first, then create a window or renderer, and the settings will be applied to the newly created renderer/window/etc

osiSettings detailed
--------------------

###osi.settings.renderer

* `int minVerMajor, int minVerMinor` - these can set the requested OpenGL context to a specific version. By default 3.2 (major=3 , minor=2) is set (OR 0 AND 0 - signaling to ignore- not shure atm what value it should be for default)
* `bool oneRendererPerGPU` - when creating a window, just one renderer per GPU will be created. If a renderer is already present on a GPU (created by another window), and a new window is created on that same GPU, the renderer that is already present on that GPU will be used for rendering on the new window. DEFAULT value: true - this is the default behaviour of osi.
* `bool oneRendererPerMonitor` - when a window is created, a maximum of one renderer per monitor will be created. If the monitor that the window will be created on already has a renderer created on it, this renderer will be used instead. DEFAULT value: false.
* `bool oneRendererPerWin` - Set this to true and each window will have it's own renderer when it's created. DEFAULT value: false.
* `bool oneRenderer` - Setting this will auto-create only one renderer, if no renderer is present, and each window that will be created will use the same renderer. DEFAULT value: false.
* `bool noAutocreateRenderer` - No renderer will be created. You must manually create a renderer and for each window you must set `osiWindow::glr`. DEFAULT value: false.
* `osiRenderer *customRenderer` - You can set this pointer to a custom-created renderer and the next window(s) will use this renderer. DEFAULT value: NULL.
* `osiRenderer *shareGroup` - When a renderer is created, this renderer will be used for the glShareLists (wglShareLists/etc) and data will be shared with this shareGroup renderer. Keep this setting in mind if you want to create multiple windows/renderers - it's _very inportant_. DEFAULT value: NULL.
* `bool legacyCompatibility` - When creating a 3.2+ OpenGL renderer, if this setting is set to false, old legacy functions (glBegin(GL_QUADS), glVertex()/ all OpenGL 1.0- 2.x functions that got deprecated) will not work anymore. If this is set to true, the compatibility extension ([ARB_compatibility](http://www.opengl.org/registry/specs/ARB/compatibility.txt)) will be active. Renderers with this setting on (not 100% shure), will work a little bit slower. DEFAULT value: true.
* `bool debugRenderer` - Slower oGL context, but lots of bug checks and reports. Used when developing applications. DEFAULT value: false. (can't find how to make this work under MacOS atm)
* `void setOneRenderer()` - Sets the `osi.settings.renderer.oneRenderer option to true, and all others to false.
* `void setOneRendererPerGPU()` - Sets the `osi.settings.renderer.oneRendererPerGPU' option to true, and all others to false.
* `void setOneRendererPerMonitor()` - Sets the `osi.settings.renderer.oneRendererPerMonitor` option to true and all others to false.
* `void setNoAutocreateRenderer()` - Sets the `osi.settings.renderer.noAutocreateRenderer` option to true and all others to false.
* `void setOneRendererPerWindow()` - Sets the `osi.settings.renderer.oneRendererPerWindow' option to true and all others to false.
* `void setCustomRenderer(osiRenderer *r)` - Sets `osi.settings.renderer.customRenderer' pointer to a custom created renderer.

### osi.settings.pixelFormat

* `bool renderOnWindow` - Select a renderer that can draw on windows. All 3 types of renderOn... can be activated. DEFAULT: true.
* `bool renderOnBitmap` - Select a renderer that can draw to bitmaps. DEFAULT: false.
* `bool renderOnPBuffer` - Select a renderer that can draw on pixel buffers. DEFAULT: false.
* `bool onlyAccelerated` - Create ONLY renderers that are hardware accelerated. DEFAULT: false.
* `bool dblBuffer` - Create a double buffer for the window's front buffer. DEFAULT: true.
* `int colorSize` - Color buffer size in bits (red + green + blue). DEFAULT: 24 - 8red 8green 8blue. On some systems, if selecting 32bits, RGBX is used and on others RGBA - RGBX discards the values that should be assigned for alpha. Better to just set the alphaSize value.
* `int redSize` - Red pixel channel size in bits. DEFAULT: 8.
* `int greenSize` - Green pixel channel size in bits. DEFAULT: 8.
* `int blueSize` - Blue pixel channel size in bits. DEFAULT: 8.
* `int alphaSize` - Alpha pixel channel size in bits. DEFAULT: 8.
* `int depthSize` - Depth size in bits. DEFAULT: 16.
* `int stencilSize` - Stencil size in bits. DEFAULT: 8.
* `bool sampleBuffers` - If using MSAA. DEFAULT: false.
* `int samples` - When using MSAA, this is the number of samples (2- 8). DEFAULT: 4.
* `bool transparent` - Use transparency. DEFAULT: false;
* `int transparentRedSize` - When using transparency, red channel size in bits. DEFAULT: 8.
* `int transparentGreenSize` - When using transparency, green channel size in bits. DEFAULT: 8.
* `int transparentBlueSize` - When using transparency, blue channel size in bits. DEFAULT: 8.
* `int transparentAlphaSize` - When using transparency, alpha channel size in bits. DEFAULT: 8.


