Starting from NVIDIA driver version 526.47, NVIDIA is shipping game-specific optimizations for Minecraft. Unfortunately, these optimizations cause crashes in Sodium when performing certain actions, such as going through portals and reloading chunks. 

A workaround has been implemented for this issue in Sodium 0.4.7 and above, which seems to have mitigated the problem for most users. However, some users have reported significant performance loss, and the game crashing even with the workaround enabled.

An NVIDIA rep has seen the issue report and has filed an internal bug report at NVIDIA, but the issue has still not been resolved.

### What can you do as a user?

If you are using Sodium on an NVIDIA graphics card with the latest drivers installed, and you are not experiencing any of the issues mentioned above, then congratulations, you're in the clear!

If you are using Sodium version 0.4.7 and above, and are experiencing some of the issues mentioned above, then your only option of getting rid of the problem is to downgrade your graphics card driver to a version before 526.47, or just not use Sodium until the problem gets resolved.

More information can be found in the [GitHub issue report](https://github.com/CaffeineMC/sodium-fabric/issues/1486).
