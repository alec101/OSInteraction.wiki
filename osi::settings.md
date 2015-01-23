Overview
--------

This class, at the moment, is divided between renderer settings and pixel format settings. When a renderer is created, these settings struct is checked and the renderer's parameters and window pixel format are used from it.

If you want different settings for a renderer or window, change these settings first, then create a window or renderer, and the settings will be applied to the newly created renderer/window/etc

osiSettings detailed
--------------------

###osi.settings.renderer

* `int minVerMajor`                /// [default= 3]
* `int minVerMinor`                /// [default= 2]
* `bool oneRendererPerGPU`         /// [default] - autocreates a renderer - if a renderer is already created on window's GPU, it uses that renderer
* `bool oneRendererPerMonitor`     /// if no info on GPU's, this is the fallback - autocreates a renderer - one renderer per monitor and assigns it to the next created window
* `bool oneRendererPerWin`         /// set this to create one renderer per each next created windows
* `bool oneRenderer`               /// set this to create only one renderer / use existing renderer when creating windows
* `bool noAutocreateRenderer`      /// no renderer autocreated - you must manually create a renderer and for each window you must set osiWindow::glr pointer to point to a manually created renderer
* `osiRenderer *customRenderer`    /// [default NULL] - when creating the next window(s), use this renderer instead (oneRendererPerXXX/oneRenderer are ignored)
* `osiRenderer *shareGroup`        /// [default NULL] - after a renderer is created, you can set this pointer to point to it, and the next created renderers will share data (wglShareLists / etc)
* `bool legacyCompatibility`       /// [default true] - using legacy (OpenGL 1.0 - 2.x) functions. If set to false, the old ways to draw stuff will not work.
* `bool debugRenderer`             /// [default false] - slower opengl context, but lots of bug checks and reports. used when developing applications
* `void setOneRenderer()`           { oneRenderer= true;  oneRendererPerGPU= false; oneRendererPerMonitor= false; noAutocreateRenderer= false; oneRendererPerWin= false; customRenderer= NULL; }
* `void setOneRendererPerGPU()`     { oneRenderer= false; oneRendererPerGPU= true;  oneRendererPerMonitor= false; noAutocreateRenderer= false; oneRendererPerWin= false; customRenderer= NULL; }
* `void setOneRendererPerMonitor()` { oneRenderer= false; oneRendererPerGPU= false; oneRendererPerMonitor= true;  noAutocreateRenderer= false; oneRendererPerWin= false; customRenderer= NULL; }
* `void setNoAutocreateRenderer()`  { oneRenderer= false; oneRendererPerGPU= false; oneRendererPerMonitor= false; noAutocreateRenderer= true;  oneRendererPerWin= false; customRenderer= NULL; }
* `void setOneRendererPerWindow()`  { oneRenderer= false; oneRendererPerGPU= false; oneRendererPerMonitor= false; noAutocreateRenderer= false; oneRendererPerWin= true;  customRenderer= NULL; }
* `void setCustomRenderer(osiRenderer *r)` { customRenderer= r; }




