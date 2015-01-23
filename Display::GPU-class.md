This class is purely informal, but knowing where to create a renderer is something very important for OpenGL. Simply creating a OpenGL context on a monitor that is attached to a specific GPU, will make that context use that's GPU's resources and driver.

Rant:

If GPU information would be supplied by OpenGL somehow and maybe monitor information too (a simple monitor position would do), that would've saved countless hours of research, headaches, etc, because this simple information is one of the hardest to acquire. In windows GPU info is get using direct3D, in Linux is easier, using XRandR extension and under MacOS, this info is pretty much unavailable - some code is there, but 100% I am not shoure that it works - further tests must be done and i lack a proper Mac.

## osiGPU class members

### `str8 name`
GPU description, whatever was found about it

-
### `bool primary`
The primary GPU is the GPU that has the primary monitor attached to it.

-
### `int16_t nrMonitors`
Number of monitors that are attached to this GPU.

-
### `osiMonitor **monitor`
An array of osiMonitors pointers with all the monitors that are attached to this GPU. The array has `GPU::nrMonitors` elements.

-
### `int32_t ram`
WORK IN PROGRESS - this should hold how much ram the GPU has. unfortunately, this information is a pain to get.

-
### `int32_t clock`
WORK IN PROGRESS - this should hold the clock speed of the GPU. unfortunately, this information is a paint to get.




