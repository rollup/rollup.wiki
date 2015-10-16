Rollup exports an object with a single method, `rollup`:

```js
var rollup = require( 'rollup' );

rollup.rollup({
  // The bundle's starting point. This file will be
  // included, along with the minimum necessary code
  // from its dependencies
  entry: 'main.js'
}).then( function ( bundle ) {
  // Generate bundle + sourcemap
  var result = bundle.generate({
    // output format - 'amd', 'cjs', 'es6', 'iife', 'umd'
    format: 'cjs'
  });

  fs.writeFileSync( 'bundle.js', result.code );

  // Alternatively, let Rollup do it for you
  // (this returns a promise). This is much
  // easier if you're generating a sourcemap
  bundle.write({
    format: 'cjs',
    dest: 'bundle.js'
  });
});
```


## rollup.rollup( options )

Returns a Promise that resolves with a `bundle`. The following `options` are supported (only `entry` is required):

### entry

`String` **required** The bundle's entry point (e.g. your `main.js` or `app.js` or `index.js`)

### external

`Array` of strings. A list of external module IDs. This allows you to, for example, depend on CommonJS dependencies installed via npm:

```js
// app.js
import moment from 'moment';

setInterval( function () {
  var timeStr = moment().format( 'h:mm:ss a' );
  console.log( 'the time is ' + timeStr );
}, 1000 );

// build.js
rollup.rollup({
  entry: 'app.js',
  external: [ 'moment' ]
}).then(...)
```

### transform

`Function` or `Array` of functions to transform source code before bundling happens:

```js
rollup.rollup({
  entry: 'app.js',
  transform: function ( source, id ) {
    // * `source` is the module's source code
    // * `id` is the module's resolved ID
    //   (which is usually the filename)
    return source.replace( /__ENV__/g, 'production' );
  }
}).then(...)
```

*Note: transformers do not play well with sourcemaps!*

### resolveExternal

`Function` or `Array` of functions for resolving an external module ID:

```js
// app.js
import { myLib } from 'my-lib';
/* app goes here */

// build.js
rollup.rollup({
  entry: 'app.js',
  resolveExternal: function ( id, importer ) {
    // * `id` is e.g. 'my-lib'
    // * `importer` is e.g. '/path/to/app.js'
    return '/path/to/my-packages/' + id + '.js';
  }
}).then(...)
```

The default `externalResolver` function looks in parent `node_modules` folders for packages that support [[jsnext:main]].

### resolveId

`Function` or `Array` of functions for resolving module IDs.

```js
rollup.rollup({
  entry: 'app.js',
  resolveId: function ( importee, importer, options ) {
    // * `importee` is the module to resolve, e.g. the
    //   '../foo' in `import foo from '../foo'`
    // * `importer` is a resolved module ID
    // * `options` is an object with `external` and
    //   `resolveExternal` properties (see above)
    return customResolutionAlgorithm( importer, importee );
  }
}).then(...)
```

### load

`Function` or `Array` of functions for turning a module ID into source code.

```js
rollup.rollup({
  entry: 'app.js',
  load: function ( id, options ) {
    // * `id` is a resolved module ID
    // * `options` is an object with a `transform`
    //   property (see above)
    if ( !cache.has( id ) ) {
      cache.set( id, fs.readFileSync( id, 'utf-8' ) );
    }
    return cache.get( id );
  }
}).then(...)
```


## bundle.generate( options )

Returns a `{ code, map }` object, where `map` is a sourcemap, assuming the `sourceMap: true` option is set. The following `options` are supported (none are required, but `format` is highly recommended):

### format

`String` The format of the generated bundle. One of the following:

* `amd` – Asychronous Module Definition, used with module loaders like RequireJS
* `cjs` – CommonJS, suitable for Node and Browserify/Webpack
* `es6` (default) – Keep the bundle as an ES6 file
* `iife` – A self-executing function, suitable for inclusion as a `<script>` tag
* `umd` – Universal Module Definition, works as `amd`, `cjs` and `iife` all in one

### exports

`String` What export mode to use. Defaults to `auto`, which guesses your intentions based on what the `entry` module exports:

* `default` – suitable if you're only exporting one thing using `export default ...`
* `named` – suitable if you're exporting more than one thing
* `none` – suitable if you're not exporting anything (e.g. you're building an app, not a library)

The difference between `default` and `named` affects how other people can consume your bundle. If you use `default`, a CommonJS user could do this, for example:

```js
var yourLib = require( 'your-lib' );
```

With `named`, a user would do this instead:

```js
var yourMethod = require( 'your-lib' ).yourMethod;
```

The wrinkle is that if you use `named` exports but *also* have a `default` export, a user would have to do something like this to use the default export:

```js
var yourMethod = require( 'your-lib' ).yourMethod;
var yourLib = require( 'your-lib' )['default'];
```

### moduleId

`String` An ID to use for AMD/UMD bundles:

```js
var code = bundle.generate({
  format: 'amd',
  moduleId: 'my-bundle'
}).code;

// -> define(['my-bundle'],...
```

### moduleName

`String` The name to use for the module for UMD/IIFE bundles (**required** for bundles with exports):

```js
var code = bundle.generate({
  format: 'iife',
  moduleName: 'MyBundle'
}).code;

// -> var MyBundle = (function () {...
```

### globals

`Object` of `id: name` pairs (e.g. with `import Backbone from 'backbone'`, `backbone` is the `id`, `Backbone` is the global `name`, as in `window.Backbone`), used for UMD/IIFE bundles:

```js
var code = bundle.generate({
  format: 'iife',
  moduleName: 'MyBundle',
  globals: {
    backbone: 'Backbone',
    underscore: '_'
  }
}).code;
```

### indent

`String` the indent string to use, for formats that require code to be indented (AMD, IIFE, UMD). Can also be `false` (no indent), or `true` (the default – auto-indent)

```js
var code = bundle.generate({
  format: 'amd',
  indent: false
}).code;
```

### banner/footer

`String` A string to prepend/append to the bundle. (Note: `banner` and `footer` options will not break sourcemaps)

```js
var code = bundle.generate({
  format: 'cjs',
  banner: '/* my-library version ' + version + ' */',
  footer: '/* follow me on Twitter! @rich_harris */'
}).code;
```

### intro/outro

`String` Similar to `banner` and `footer`, except that the code goes *inside* any format-specific wrapper

```js
var code = bundle.generate({
  format: 'umd',
  intro: 'var ENVIRONMENT = "production";'
}).code;
```

### sourceMap

Whether to generate a sourcemap. If `true`, the return value from `bundle.generate(...)` will include a `map` property, which is a [sourcemap](http://www.html5rocks.com/en/tutorials/developertools/sourcemaps/) with two methods:

* `map.toString()` – shorthand for `JSON.stringify( map )`
* `map.toUrl()` – generates a data URI, suitable for appending to a file

### sourceMapFile

`String` The location of the generated bundle. If this is an absolute path, all the `sources` paths in the sourcemap will be relative to it. The `map.file` property is the basename of `sourceMapFile`, as the location of the sourcemap is assumed to be adjacent to the bundle.

```js
var result = bundle.generate({
  format: 'cjs',
  sourceMap: true,
  sourceMapFile: '/path/to/my-package/dist/bundle.js'
});

result.map.file; // 'bundle.js'
result.map.sources; // ['../src/main.js', '../src/foo.js', ...]

fs.writeFileSync( 'dist/bundle.js', result.code +
  '\n//# sourceMappingURL=bundle.js.map' );
fs.writeFileSync( 'dist/bundle.js.map', result.map.toString() );
```

### useStrict

`true` or `false` (defaults to `true`) – whether to include the 'use strict' pragma at the top of generated non-ES6 bundles. Strictly-speaking (geddit?), ES6 modules are *always* in strict mode, so you shouldn't disable this without good reason.

```js
var result = bundle.generate({
  format: 'cjs',
  useStrict: false
});
```


## bundle.write( options )

Similar to `bundle.generate`, except that it writes the file (and accompanying sourcemap file, if appropriate) to the file system. Returns a Promise.

The options are as per `bundle.generate`, with one additional required option, `dest`, and two slightly different options, `sourceMap` and `sourceMapFile`:


### dest

The file to write to. If `options.sourceMap === true`, two files will be created – `dest` and `dest + '.map`.


### sourceMap

If `true`, a separate sourcemap file will be created. If `inline`, the sourcemap will be appended to the resulting `dest` file as a data URI.

```js
// sourcemap as separate file (recommended) -
// creates bundle.js and bundle.js.map
bundle.write({
  dest: 'bundle.js',
  format: 'cjs',
  sourceMap: true
});

// inline sourcemap - creates bundle.js
bundle.write({
  dest: 'bundle.js',
  format: 'cjs',
  sourceMap: 'inline'
});
```


### sourceMapFile

This option is unnecessary, as it defaults to the value of `dest`.