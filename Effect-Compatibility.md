The `EffectPass` prevents bad combinations of effects. But why are some effects incompatible with others? On a technical level, every effect could easily be merged, but some combinations will produce bad results. The following example shows a combination of a `BokehEffect` and an `SMAAEffect`, in that order:

<img src="https://vanruesc.github.io/postprocessing/public/demo/images/bokeh-smaa.png" alt="Bokeh-SMAA">

Both effects fetch samples from the input buffer to calculate the new pixel. This means that convolution effects must run before all other effects. Otherwise, they would work with outdated data and produce discontinuities. That also means that there cannot be more than one convolution effect per `EffectPass`. The next image shows the same effects in reversed order:

<img src="https://vanruesc.github.io/postprocessing/public/demo/images/smaa-bokeh.png" alt="SMAA-Bokeh">

Notice how the discontinuities from earlier disappeared. However, this time the `SMAAEffect` was swallowed altogether by the `BokehEffect` because it drew data from the input buffer.
