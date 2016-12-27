* [rollup-cli](https://github.com/rollup/rollup/wiki/Command-Line-Interface)
* [grunt-rollup](https://www.npmjs.com/package/grunt-rollup)
* [gobble-rollup](https://www.npmjs.com/package/gobble-rollup)
* [fly-rollup](https://www.npmjs.com/package/fly-rollup)
* [start-rollup](https://github.com/tunnckocore/start-rollup)
* [express-middleware-rollup](https://www.npmjs.com/package/express-middleware-rollup)
* [rollup-endpoint](https://github.com/mindeavor/rollup-endpoint) (express-compatible, serves from memory)

## Gulp usage

*We do not recommend to use gulp/stream wrappers around rollup, because they can introduce unexpected issues. Use Rollup API directly.*

```js
var gulp = require('gulp');
var rollup = require('rollup').rollup;
var commonjs = require('rollup-plugin-commonjs');
var nodeResolve = require('rollup-plugin-node-resolve');

gulp.task('script', function () {
  return rollup({
    entry: 'src/js/main.js',
    plugins: [
      nodeResolve({ jsnext: true }),
      commonjs()
    ]
  }).then(function (bundle) {
    return bundle.write({
      format: 'iife',
      dest: 'dist/js/main.js'
    });
  });
});
```