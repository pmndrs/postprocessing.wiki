In order to use this library with the WebVR framework [A-Frame](https://aframe.io/), you'll need to register a custom system as shown [in this example](https://jsfiddle.net/rfa1kou8/). A-Frame doesn't support `three@0.102.x` yet, so you have to use a version of `postprocessing` that's lower than `6.0.0`.

Note that the given example replaces the `render` method of the main `WebGLRenderer` instance with a wrapper method that lets the `EffectComposer` decide when things should be rendered. There's currently no other way to disable the automatic render behaviour of A-Frame.
