## How It Works

The [Effect framework](https://github.com/vanruesc/postprocessing/wiki/Custom-Effects) defines a simple shader format for easy merging. The merging process gathers and prefixes functions, varyings, uniforms and macros to produce a single compound shader. This shader processes texels from an input buffer which usually contains the rendered scene colors. As each texel passes through the effect function chain, intermediate results are blended with previous results. The final result is written to an output buffer or to screen.

## Effect Execution Order

Effect merging can drastically increase pixel throughput as it reduces the amount of fullscreen render operations per frame. This, however, is still just a tool for you to improve performance. Sometimes, you'll need to split effects into separate passes to achieve the best results. For instance, SMAA should usually be applied first to avoid conflicts with other effects, but some effects may introduce new aliasing artifacts further down the line. If that's the case, it can be a better option to run these effects in a separate pass before SMAA.

The `EffectPass` sorts effects based on whether or not they read data from the input buffer or rely on depth. Other effects will be rendered in the order in which they were added. The recommended order for common effects is as follows:

1. SMAA
2. SSR (NYI)
3. SSAO
4. DoF
5. Motion Blur (NYI)
6. Chromatic Aberration
7. Bloom
8. God Rays
9. Vignette
10. Tone Mapping
11. LUT / Color Grading
12. Noise / Film Grain

## Effect Compatibility

> The `EffectPass` prevents bad combinations of effects and informs the user about potential issues. 

Convolution effects and effects that transform texture coordinates inside the fragment shader cannot be merged with each other. To use such effects together, you'll need to use multiple `EffectPass` instances. While it's technically possible to merge all effects, some combinations will produce undesired results in the form of visual discontinuities and artifacts. The following example shows a combination of a `PixelationEffect` and an `SMAAEffect`:

| SMAA | With Pixelation | Extreme Pixelation |
|-|-|-|
| [![uv01](https://user-images.githubusercontent.com/9214917/110244207-e6744e00-7f5d-11eb-8ff2-cb700a11b1c2.jpg)](https://user-images.githubusercontent.com/9214917/110244207-e6744e00-7f5d-11eb-8ff2-cb700a11b1c2.jpg) | [![uv02](https://user-images.githubusercontent.com/9214917/110244211-eecc8900-7f5d-11eb-8863-26ce7da1ed22.jpg)](https://user-images.githubusercontent.com/9214917/110244211-eecc8900-7f5d-11eb-8863-26ce7da1ed22.jpg) | [![uv03](https://user-images.githubusercontent.com/9214917/110244214-f1c77980-7f5d-11eb-8e28-38c1a91f9739.jpg)](https://user-images.githubusercontent.com/9214917/110244214-f1c77980-7f5d-11eb-8e28-38c1a91f9739.jpg) |

Pixelation transforms texture coordinates for individual fragments. SMAA then works based on these coordinates but calculates its own offsets to blend texels with neighbors. As a result, the antialiased lines show up in the final image. The image on the right shows the extreme case where the pixelation reduces the scene into a single pixel.
