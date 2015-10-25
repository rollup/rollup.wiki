**This page is under construction – it relates to an unreleased feature. See https://github.com/rollup/rollup/pull/209 for more details**

Plugins allow you to customise Rollup's behaviour by, for example, transpiling code before bundling, or finding third-party modules in your `node_modules` folder.


## List of plugins

* [babel](https://github.com/rollup/rollup-plugin-babel) – transpile code with Babel
* [commonjs](https://github.com/rollup/rollup-plugin-commonjs) – convert CommonJS modules to ES6
* [json](https://github.com/rollup/rollup-plugin-json) – convert JSON to ES6
* [npm](https://github.com/rollup/rollup-plugin-npm) – use modules from `node_modules`, installed with npm
* [replace](https://github.com/rollup/rollup-plugin-replace) – replace occurrences of a set of strings


## Using plugins

Rollup accepts an array of plugins:

```js
import { rollup } from 'rollup';
import commonjs from 'rollup-plugin-commonjs';

rollup.rollup({
  entry: 'main.js',
  plugins: [ commonjs({ jsnext: true, main: true }) ]
}).then(...);
```

Consult each plugin's documentation for detailed documentation.

Plugins are not currently supported via the CLI.


## Creating plugins

Your plugin package should export a function that returns an object with one or more of the following properties:

* `load` – a custom `id => code` loader
* `resolveId` – a custom `( importee, importer ) => id` resolver (useful for e.g. locating third-party dependencies)
* `transform` – a `source => code` or `source => { code, map }` transformer function
* `intro` – a function for generating intro text
* `outro` – a function for generating outro text

More properties may be supported in future, as and when they prove necessary.

### Conventions

TK...