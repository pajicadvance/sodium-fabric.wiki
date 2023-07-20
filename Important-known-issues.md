## Transparent objects do not render properly

**Problem:** Due to the lack of translucency sorting in Sodium, transparent objects such as water or glass show visual artifacts under certain conditions.

**Status:** Multiple solutions have been proposed, but due to the complex nature of the problem, which one of them should be used has not been decided yet.

More information can be found in the [GitHub issue report](https://github.com/CaffeineMC/sodium-fabric/issues/38).

## Mods that utilize the Fabric Rendering API do not work correctly with Sodium

**Problem:** Sodium does not support the Fabric Rendering API, and using mods that utilize it with Sodium causes visual corruption and crashes.

**Status:** The current workaround is to install [Indium](https://modrinth.com/mod/indium), an add-on for Sodium that provides support for the Fabric Rendering API. Integrated support for the Fabric Rendering API will be available in a future version of Sodium.

More information can be found in the [GitHub issue report](https://github.com/CaffeineMC/sodium-fabric/issues/5).

## Certain chunks disappear and reappear at certain angles

**Problem:** Due to inaccuracies in Sodium's chunk culling algorithm, some chunks may disappear and reappear even when they are in the player's viewpoint.

**Status:** A fix for this problem will be included with the release of Sodium 0.5.

More information can be found in the [GitHub issue report](https://github.com/CaffeineMC/sodium-fabric/issues/872).