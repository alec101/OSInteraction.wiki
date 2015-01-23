

###osinteraction members that deal with renderers
* `osi.glRenderers chainList` - each renderer when is created, is added in this list of chainlist nodes. * `osi.glRenderers.nrNodes` is the number of created renderers that osi can use.
* `osiRenderer *glr` - currently active renderer (the osi.glMakeCurrent() one). This can be null, meaning there's no renderer active.

* osiRenderer *assignRenderer(osiWindow *w)` - Create or assign a renderer to selected window, using current settings from `osi.settings.renderer`. Returns a pointer to the renderer or null if failed, somehow.
* osiRenderer *createRendererMon(osiMonitor *m)` Create a custom renderer, that will surely work on selected monitor. Returns the created renderer, or null if failed.
* osiRenderer *createRendererWin(osiWindow *w)` - WIP create a custom renderer, that will be asigned to specified window WIP
* void delRenderer(osiRenderer *)` - Deletes the specified renderer and makes shoure that windows and monitors that used it, know about it.
