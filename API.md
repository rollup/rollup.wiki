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

  fs.writeFileSync( 'bundle.js', result.code + '\n//# sourceMappingURL=bundle.js.map' );
  fs.writeFileSync( 'bundle.js.map', result.map.toString() );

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
