This library exposes a standard `main` ES5 bundle for backwards compatibility as well as the default `module` [entry point](https://github.com/vanruesc/postprocessing/blob/master/package.json#L6-L7) for modern bundlers such as Rollup and Webpack 2.

For more information on how to setup Webpack, take a look at the [example Webpack configuration](https://gist.github.com/vanruesc/8f38de6db134f31dbb6535d42f79ac8c) and the official [Webpack documentation](https://webpack.js.org/guides/getting-started/). The example configuration uses the following dependencies:

```js
"devDependencies": {
	"babel-core": "x.x.x",
	"babel-loader": "x.x.x",
	"babel-preset-env": "x.x.x",
	"webpack": "x.x.x"
}
```

Instead of the recommended `babel-preset-env`, you could also use `babel-preset-es2015`.
