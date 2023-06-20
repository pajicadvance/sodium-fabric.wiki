## Transparent objects do not render properly

**Problem:** Due to the lack of translucency sorting in Sodium, transparent objects such as water or glass show visual artifacts under certain conditions.

**Status:** Multiple solutions have been proposed, but due to the complex nature of the problem, which one of them should be used has not been decided yet.

More information can be found in the [GitHub issue report](https://github.com/CaffeineMC/sodium-fabric/issues/38).

## Terrain flickers when breaking blocks on some Intel integrated graphics

**Problem:** On some Intel graphics products, the terrain flickers momentarily after a chunk update occurs, or there is consistent flickering in certain chunks.

**Status:** Unfortunately, there is no way of knowing what exactly is causing this issue, so fixing it is impossible at the moment.

More information can be found in the [GitHub issue report](https://github.com/CaffeineMC/sodium-fabric/issues/869).

## Certain chunks disappear and reappear at certain angles

**Problem:** Due to inaccuracies in Sodium's chunk culling algorithm, some chunks may disappear and reappear even when they are in the player's viewpoint.

**Status:** A fix for this problem is currently in the works.

More information can be found in the [GitHub issue report](https://github.com/CaffeineMC/sodium-fabric/issues/872).