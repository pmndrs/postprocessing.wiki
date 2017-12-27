This library relies on Rollup for bundling. An example configuration file can be found [here](https://gist.github.com/vanruesc/42023bc4a7fd91a4f3105466bc7c72c0). When using Babel with Rollup, you can define your Babel configuration in a seperate file as shown [here](https://gist.github.com/vanruesc/8099aa02747c84f8d9f685a5a53837f0). This example setup uses the following dependencies:

```js
"devDependencies": {
	"babel-core": "x.x.x",
	"babel-plugin-external-helpers": "x.x.x",
	"babel-preset-env": "x.x.x",
	"rollup": "x.x.x",
	"rollup-plugin-babel": "x.x.x",
	"rollup-plugin-node-resolve": "x.x.x"
}
```

For more information on how to configure Rollup, see the official [Rollup documentation](https://rollupjs.org/#command-line-reference).