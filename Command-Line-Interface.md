The command line interface allows you to do most of the things you'd do with the [[JavaScript API]].

First, install rollup as a global module:

```bash
npm install -g rollup
```

(Alternatively, if you're using the `rollup` command in the context of an [npm run script](http://blog.keithcirkel.co.uk/how-to-use-npm-as-a-build-tool/), you can install it as a devDependency for each project, using `npm i -D rollup`.)

Run `rollup -h` or `rollup --help` to view usage instructions.

## Usage

```bash
rollup [options] <entry file>
```

* `-v`, `--version` – show version number
* `-c`, `--config` - Use this config file (if argument is used but value is unspecified, defaults to rollup.config.js)
* `-i`, `--input` – input (alternative to &lt;entry file&gt;)
* `-o`, `--output` – output (if absent, prints to stdout. See note 1)
* `-f`, `--format` – the output format (see [format](https://github.com/rollup/rollup/wiki/JavaScript-API#format))
* `-e`, `--external` – comma-separated list of module IDs to exclude (see [external](https://github.com/rollup/rollup/wiki/JavaScript-API#external))
* `-g`, `--globals` – comma-separated list of `id:name` pairs (see [globals](https://github.com/rollup/rollup/wiki/JavaScript-API#globals), and note 2)
* `-n`, `--name` – name of bundle in UMD/IIFE output (see [moduleName](https://github.com/rollup/rollup/wiki/JavaScript-API#modulename))
* `-u`, `--id` – ID for AMD module (default is anonymous) (see [moduleId](https://github.com/rollup/rollup/wiki/JavaScript-API#moduleid))
* `-m`, `--sourcemap` – generate sourcemap (`-m inline` for inline map)
* `--no-strict` – disable 'use strict' in generated code
* `--no-indent` – disable indentation

### Notes

1. When piping to stdout, only inline sourcemaps are permitted
2. Any IDs included with the `--globals` option are automatically added as `--external` modules


## Examples

```bash
# create a self-executing bundle...
rollup --format iife -- src/app.js > build/app.js

# ...with inline sourcemaps:
rollup -f iife --sourcemap inline -- src/app.js > build/app.js

# create a bundle with dependencies on jQuery and Angular,
# with a sourcemap in a separate file
rollup -f iife --globals jquery:jQuery,angular:ng \
  -i src/app.js -o build/app.js -m build/app.js.map
```

If using the `-c` or `--config` option, the config file should look something like:

```javascript
import babel from 'rollup-plugin-babel';

export default {
  entry: 'src/main.js',
  plugins: [ babel() ],
  format: 'umd'
};
```