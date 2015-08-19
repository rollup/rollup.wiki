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
  // (this returns a promise)
  bundle.write({
    format: 'cjs',
    dest: 'bundle.js'
  });
});
```


## rollup.rollup( options )

Returns a Promise that resolves with a `bundle`. The following `options` are supported:

### entry

`String` Required. The bundle's entry point (e.g. your `main.js` or `app.js` or `index.js`)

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

`Function` A custom function for resolving an external module ID:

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

`Function` A custom function for resolving module IDs.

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

`Function` A custom function for turning a module ID into source code.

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