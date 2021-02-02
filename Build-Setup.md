## Bundling

This library exposes a `main` CJS bundle for backwards compatibility as well as a `module` [entry point](https://github.com/vanruesc/postprocessing/blob/master/package.json#L6-L7) for modern bundling tools that support module resolution. The CJS bundles that are included in the NPM package are deprecated and will be removed in the next major release.

To get started, pick a bundler of your choice:
- [esbuild](https://github.com/evanw/esbuild)
- [swc](https://github.com/swc-project/swc)
- [rollup](https://github.com/rollup/rollup)
- [webpack](https://github.com/webpack/webpack)
- [parcel](https://github.com/parcel-bundler/parcel)

This list is not exhaustive, so feel free to look around for another tool that best serves your needs.

### Example

The following basic example uses `esbuild` for bundling.

<details><summary>Required Dependencies</summary>
<p>

#### package.json

```json
"dependencies": {
	"postprocessing": "x.x.x",
	"three": "x.x.x"
},
"devDependencies": {
	"esbuild": "x.x.x"
}
```

</p>
</details>

<details><summary>Example App</summary>
<p>

#### src/app.js

```js
import { EffectComposer } from "postprocessing";
console.log(EffectComposer);
```

</p>
</details>

<details><summary>Build Scripts</summary>
<p>

#### package.json
```json
"scripts": {
	"build": "esbuild src/app.js --bundle --minify --outfile=dist/app.js"
}
```

</p>
</details>

Use `npm run build` to generate the code bundle. Include the file in an HTML file to run it in a browser.

For more information about configuration, features and plugins, see the official documentation of your chosen bundler.


## Transpilation

Code transpilation prevents certain optimizations such as [tree-shaking](https://github.com/rollup/rollup#tree-shaking). Therefore, this library provides untranspiled code in the form of modules. If you want your app to run in older browsers, you can use [Babel](https://babeljs.io) or a similar tool to transpile your final bundle into ES5 code.

<details><summary>Required Dependencies</summary>
<p>

#### package.json

```json
"devDependencies": {
	"@babel/core": "x.x.x",
	"@babel/preset-env": "x.x.x"
}
```

</p>
</details>

<details><summary>Example Configuration</summary>
<p>

#### babel.config.json

```json
{
	"compact": false,
	"comments": false,
	"presets": ["@babel/preset-env"]
}
```

For more information, please refer to the [Babel documentation](https://babeljs.io/docs/en/config-files). You will also need a plugin for your bundler to integrate the transpilation process in your build setup.

</p>
</details>
