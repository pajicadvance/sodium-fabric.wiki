Starting from NVIDIA driver version 526.47, NVIDIA is shipping game-specific optimizations for Minecraft. Unfortunately, these optimizations cause crashes in Sodium when performing certain actions, such as going through portals and reloading chunks. 

A workaround has been implemented for this issue in Sodium 0.4.7 and above, which seems to have mitigated the problem for most users. However, some users have reported significant performance loss, and the game crashing even with the workaround enabled.

An NVIDIA rep has seen the issue report and has filed an internal bug report at NVIDIA, but the issue has still not been resolved.

### What can you do as a user?

In order to avoid the issues mentioned above, you **MUST** install the latest version of the [NVIDIA Graphics Driver](https://www.nvidia.com/Download/index.aspx?lang=en-us) (536.23 or newer) **AND** use a third party launcher (we recommend [Prism Launcher](https://prismlauncher.org/)).

**Using either the official Minecraft launcher or the CurseForge launcher WILL NOT WORK!**

More information can be found in the following GitHub issue reports: [#1816](https://github.com/CaffeineMC/sodium-fabric/issues/1816), [#1830](https://github.com/CaffeineMC/sodium-fabric/issues/1830).
