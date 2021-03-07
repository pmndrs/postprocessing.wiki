## How It Works

The [Effect framework](https://github.com/vanruesc/postprocessing/wiki/Custom-Effects) defines a simple shader format for easy merging via the [EffectPass](https://vanruesc.github.io/postprocessing/public/docs/class/src/passes/EffectPass.js~EffectPass.html). Effects are merged into a single compound shader by gathering and prefixing shader functions, varyings, uniforms and macros. The shader is then used to process texels from an input buffer which usually contains the rendered scene colors. Texels pass through the effect function chain and intermediate results are blended with previous results. The final result is written to an output buffer or to screen.

## Effect Execution Order

Effect merging can drastically improve performance by reducing the amount of fullscreen render operations but it doesn't work for every effect combination - it's sometimes necessary to split effects into separate passes to achieve optimal results. For instance, SMAA should usually be applied first to avoid conflicts with other effects but some effects may introduce new aliasing artifacts at a later stage. If that'ts the case, it can be better to run these effects in a separate pass before SMAA.

The `EffectPass` sorts effects based on whether or not they read data from the input buffer or rely on depth. Other effects will be rendered in the order in which they were added. The recommended order for common effects is as follows:

- SMAA
- SSR (NYI)
- SSAO
- DoF
- Motion Blur (NYI)
- Chromatic Aberration
- Bloom
- God Rays
- Vignette
- Tone Mapping
- LUT / Color Grading
- Noise / Film Grain

## Effect Compatibility

> The `EffectPass` prevents bad combinations of effects and informs the user about potential issues. 

Convolution effects and effects that transform texture coordinates inside the fragment shader cannot be merged with each other. To use such effects together, you'll need to use multiple `EffectPass` instances. While it's technically possible to merge all effects, some combinations will produce undesired results in the form of visual discontinuities and artifacts. The following example shows a combination of a `PixelationEffect` and an `SMAAEffect`:

| SMAA | with Pixelation | Exaggerated Pixelation |
|-|-|-|
| [![uv01](https://user-images.githubusercontent.com/9214917/110244207-e6744e00-7f5d-11eb-8ff2-cb700a11b1c2.jpg)](https://user-images.githubusercontent.com/9214917/110244207-e6744e00-7f5d-11eb-8ff2-cb700a11b1c2.jpg) | [![uv02](https://user-images.githubusercontent.com/9214917/110244211-eecc8900-7f5d-11eb-8863-26ce7da1ed22.jpg)](https://user-images.githubusercontent.com/9214917/110244211-eecc8900-7f5d-11eb-8863-26ce7da1ed22.jpg) | [![uv03](https://user-images.githubusercontent.com/9214917/110244214-f1c77980-7f5d-11eb-8e28-38c1a91f9739.jpg)](https://user-images.githubusercontent.com/9214917/110244214-f1c77980-7f5d-11eb-8e28-38c1a91f9739.jpg) |

The `PixelationEffect` transforms texture coordinates in the fragment shader. The transformed UV coordinates are then passed to the `SMAAEffect` which calculates its own coordinate offsets to blend texels with neighbors from the input buffer. As a result, the antialiased lines show up in the final image. The image on the right shows an extreme case where the `PixelationEffect` reduces the scene into a single grey pixel to better highlight the artifacts.
