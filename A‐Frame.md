In order to use this library with the WebVR framework [A-Frame](https://aframe.io/), you'll need to register a custom system as shown [in this example](https://jsfiddle.net/p56agpjh/61/).

Note that the given example replaces the `render` method of the main `WebGLRenderer` instance with a wrapper method that lets the `EffectComposer` decide when things should be rendered. There's currently no other way to disable the automatic render behaviour of A-Frame.
