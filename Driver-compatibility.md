Many issues with Sodium are caused by out-of-date, incompatible, or broken graphics drivers. This page contains a list of known graphics cards with broken drivers, along with how you can fix compatibility issues with them. As per usual, most things can be fixed simply by _upgrading your graphics drivers._

### NVIDIA GPUs

As of a recent driver update, you will likely experience severe performance and stability issues when using a NVIDIA GPU.

This problem is caused by the NVIDIA forcefully enabling a software hack called "Threaded Optimizations" when it detects Minecraft. Despite the name, these optimizations only cause severe performance issues and crashes when Sodium is installed. Even when they work correctly (which is rare), they do not improve performance.

To workaround the problem, you must modify your launcher and/or system configuration to prevent the NVIDIA drivers from detecting the presence of Minecraft. Because of how the detection logic varies between Windows and Linux, the steps are slightly different between the two operating systems.

**NOTE:** Before doing anything, you _must_ ensure the latest [NVIDIA Graphics Driver](https://www.nvidia.com/Download/index.aspx?lang=en-us) (version 536.23 or newer) is installed!

##### For Windows users

The only solution is to use a third-party launcher which is known to not be detected by the drivers (such as [Prism Launcher](https://prismlauncher.org/), which we strongly recommend).

**Using either the official Minecraft launcher or the CurseForge launcher will not work!** There is a very low chance that launchers besides Prism Launcher will work correctly, because most launchers will purposefully announce that they are, in fact, running Minecraft.

##### For Linux users

You must set the environment variable `__GL_THREADED_OPTIMIZATIONS` to `0` in order to workaround the problem on Linux systems.

The [Arch Linux wiki](https://wiki.archlinux.org/title/Environment_variables) provides a general overview of how you can do this, but the exact steps you should take will depend on how your launcher was installed, and the Linux distribution you are using.

If you are using [Prism Launcher](https://prismlauncher.org/), then you can simply set the "wrapper command" within your instance's settings to `env __GL_THREADED_OPTIMIZATIONS=0`.

---

### Intel GPUs

#### 4th Generation only (Intel HD 2500/4000)

You _must_ have driver version 15.33.53.5161 or newer installed, as the drivers which Windows 10 installs automatically are not compatible with Sodium and will cause the game to freeze or crash at startup. You will need to install an updated driver using the instructions found [here](https://github.com/CaffeineMC/sodium-fabric/issues/899).

#### 10th Generation and later (Intel UHD Graphics, Intel Xe Graphics)

On some computers, you may encounter issues where chunks will "flicker" in and out of existence when placing or breaking blocks. This problem can be fixed by installing the [latest drivers](https://www.intel.com/content/www/us/en/download-center/home.html) for your GPU. 

---

### AMD GPUs

#### Terascale 2 (Windows only)

Older versions of Sodium do not work correctly on these graphics cards, resulting in an empty world where
no chunks or blocks are rendered. You must upgrade to Sodium 0.4.10 or newer to resolve the problem.

For more information, see the GitHub issue found [here](https://github.com/CaffeineMC/sodium-fabric/issues/1646).

#### Vega 56/64 (Linux only)

The game will not render correctly when using recent versions of Mesa/Linux, and you may experience hard
lock-ups or crashes of the entire computer when attempting to run Minecraft with Sodium installed.

We do not know of a guaranteed way to fix this problem. You can try using the [_Zink graphics driver_](https://docs.mesa3d.org/drivers/zink.html) (an
OpenGL-on-Vulkan implementation) with recent versions of Mesa, but you may find that performance is much worse.

For more information on this problem, please see the [GitHub issue](https://github.com/CaffeineMC/sodium-fabric/issues/1792).