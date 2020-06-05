Some passes and effects use [override materials](https://threejs.org/docs/#api/en/scenes/Scene.overrideMaterial) to render special data such as view space normals. This system has several shortcomings and fails when the scene contains a mix of instanced/skinned and basic meshes. Since version `6.14.0`, this library provides an optional workaround for this particular problem.

The workaround is disabled by default because it can have a negative impact on performance when the scene contains a lot of meshes. To enable the workaround globally for all passes and effects, do the following:

```js
import { OverrideMaterialManager } from "postprocessing";

OverrideMaterialManager.workaroundEnabled = true;
```