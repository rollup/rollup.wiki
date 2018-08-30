Plugins allow you to customise Rollup's behaviour by, for example, transpiling code before bundling, or finding third-party modules in your `node_modules` folder.

## List of plugins

_**Note:** The List of Plugins has been moved to https://github.com/rollup/awesome. If you would like to make a suggestion for a plugin, please submit a Pull Request._

## Using plugins

Rollup accepts an array of plugins:

```js
import { rollup } from 'rollup';
import nodeResolve from 'rollup-plugin-node-resolve';

rollup({
  entry: 'main.js',
  plugins: [ nodeResolve({ jsnext: true, main: true }) ]
}).then(...);
```

Consult each plugin's documentation for detailed documentation.

## Creating plugins

Your plugin package should export a function that returns an object with one or more of the following properties:

* `name` – the name of the plugin, for use in error messages and warnings
* `options` – a `( inputOptions ) => options` function that replaces or manipulates the options object passed to `rollup.rollup`. Returning `null` does not replace anything.
* `buildStart`- a `( ) => void` function that is called on each `rollup.rollup` build; you can also return a Promise.
* `buildEnd`- a `( error ) => void` function that is called when rollup has finished bundling, but before `generate` or `write` is called; you can also return a Promise. If an error occurred during the build, it is passed on to this hook.
* `resolveId` – a custom `( importee, importer ) => id` resolver (useful for e.g. locating third-party dependencies); you can also return a Promise. Returning `null` or `undefined` defers to other `resolveId` functions (and eventually the default resolution behavior); returning `false` signals that `importee` should be treated as an external module and not included in the bundle.
* `load` – a custom `( id ) => code | { code, map }` loader; you can also return a Promise. Returning `null` defers to other `load` functions (and eventually the default behavior of loading from the file system).
* `transform` – a `( source, id ) => code | { code, map }` module transformer function; you can also return a Promise.
* `renderChunk` – a `(code, { modules, exports, imports, fileName, isEntry }, outputOptions) => code | { code, map}` chunk transformer function called for each Rollup output chunk file; you can also return a Promise. If you return `null`, no transformations will be applied.
* `watchChange` - a `(file) => { }` hook that notifies a plugin whenever rollup has detected a change to a monitored file in `--watch` mode.
* ~`transformBundle` – a `( source, { format } ) => code` or `( source, { format } ) => { code, map }` bundle transformer function.~ *This hook is deprecated and may be removed in a future Rollup version. Use `renderChunk` instead.*
* ~`transformChunk` – a `( source, outputOptions, chunk ) => code | { code, map}` chunk transformer function.~ *This hook is deprecated and may be removed in a future Rollup version. Use `renderChunk` instead.*
* `generateBundle` - a `( outputOptions, bundle, isWrite ) => void` function hook called when `bundle.generate()` or `bundle.write()` is being executed; you can also return a Promise. `bundle` provides the full list of files being written or generated along with their details. 
* ~`ongenerate` - Function hook called when `bundle.generate()` is being executed.~ *This hook is deprecated and may be removed in a future Rollup version. Use `generateBundle` instead.*
* ~`onwrite` - Function hook called when `bundle.write()` is being executed, after the file has been written to disk.~ *This hook is deprecated and may be removed in a future Rollup version. Use `generateBundle` instead.*

* `intro` – an intro text or a function for generating intro text; you can also return a Promise.
* `outro` – an intro text or a function for generating outro text; you can also return a Promise.
* `banner` – a string, or a function that returns a string; you can also return a Promise.
* `footer` – a string, or a function that returns a string; you can also return a Promise.

More properties may be supported in future, as and when they prove necessary.

### Plugin context

From within all hooks, you can access a number of utility functions via `this`:
* `this.warn( warning [, position] )` - The `warning` argument can be a string or a warning object with (at minimum) a `message` property:
  ```js
  // these are equivalent
  this.warn( 'hmm...' );
  this.warn({ message: 'hmm...' });
  ```
  Use the second form if you need to add additional properties to your warning object. Rollup will augment the warning object with `plugin` (the plugin name), `code` (`PLUGIN_WARNING`) and `id` (the file being transformed) properties.

  The `pos` argument is a character index where the warning was raised. If present, Rollup will augment the warning object with `pos`, `loc` (a standard `{ file, line, column }` object) and `frame` (a snippet of code showing the error).

  These warnings will be printed by the CLI just like internally-generated warnings (except with the plugin name), or captured by custom `onwarn` handlers.
* `this.error( error [, position] )` - Equivalent to `this.warn` except that it will also abort the bundling process
* `this.resolveId(importee, importer)` - Resolve imports to module ids (i.e. file names). Uses the same hooks as Rollup itself.
* `this.isExternal( id, parentId, isResolved )` - Determine if a given module ID is external.
* `this.parse( code, acornOptions )` - Use Rollup's internal acorn instance to parse code to an AST
* `this.emitAsset( assetName, source )` - Emits a custom file to include in the output, returning its `assetId`. You can defer setting the source if you provide it later via `this.setAssetSource(assetId)`. A string or Buffer source must be set for each asset through either method or an error will be thrown on generate completion.
* `this.setAssetSource( assetId, source )` - Set the deferred source of an asset.
* `this.getAssetFileName( assetId )` - Get the file name of an asset, according to the `assetFileNames` output option pattern.
* `this.meta` - A bucket containing potentially useful Rollup metadata. eg. `this.meta.rollupVersion`

To reference an asset URL reference from within JS code, use the `import.meta.ROLLUP_ASSET_URL_[assetId]` replacement. For example:

```js
load (id) {
  const assetId = this.emitAsset('style.css', fs.readFileSync(path.resolve(assets, 'style.css')));
  return `export default import.meta.ROLLUP_ASSET_URL_${assetId}`;
}
```

represents emitting a CSS file for a module that then exports a URL that is constructed to correctly point to the emitted file from the target runtime environment.

### Advanced loaders and transformers

The `load` hook can optionally return a `{ code, ast }` object. The `ast` must be a standard ESTree AST with `start` and `end` properties for each node.

The `transform` hook, if returning an object, can also include an `ast` property. For an example of this see [rollup-plugin-json](https://github.com/rollup/rollup-plugin-json/blob/master/src/index.js) which generates a 'fake AST' to speed up Rollup's handling of large JSON files.

Only use this feature if you know what you're doing. Note that only the last AST in a chain of transforms will be used (and if there are transforms, any ASTs generated by the `load` hook will be discarded for the transformed modules.)

### Conventions

- Plugins should have a clear name with `rollup-plugin-` prefix.
- Include `rollup-plugin` keyword in `package.json`.
- Plugins should be tested. We recommend [mocha](https://github.com/mochajs/mocha) or [ava](https://github.com/avajs/ava) which support promises out of the box.
- Use asynchronous methods when it is possible.
- Document your plugin in English.
- Make sure your plugin outputs correct source mappings if appropriate.
- If your plugin uses 'virtual modules' (e.g. for helper functions), prefix the module ID with `\0`. This prevents other plugins from trying to process it

Transformer plugins (i.e. those that return a `transform` function for e.g. transpiling non-JS files) should support `options.include` and `options.exclude`, both of which can be a minimatch pattern or an array of minimatch patterns. If `options.include` is omitted or of zero length, files should be included by default; otherwise they should only be included if the ID matches one of the patterns.

Use [rollup-pluginutils](https://github.com/rollup/rollup-pluginutils) to implement this:

```js
import { createFilter } from 'rollup-pluginutils';

export default function myPlugin ( options = {} ) {
  var filter = createFilter( options.include, options.exclude );

  return {
    transform ( code, id ) {
      if ( !filter( id ) ) return;

      // proceed with the transformation...
      return {
        code: generatedCode,
        map: generatedSourceMap
      };
    }
  };
}
```

If a plugin transforms source code, it should generate a sourcemap automatically, unless there's a specific `sourceMap: false` option. Rollup only cares about the `mappings` property (everything else is handled automatically). If it doesn't make sense to generate a sourcemap (e.g. [rollup-plugin-string](https://github.com/TrySound/rollup-plugin-string), return an empty sourcemap:

```js
return {
  code: transformedCode,
  map: { mappings: '' }
};
```

If the transformation does not move code, you can preserve existing sourcemaps by returning `null`:

```js
return {
  code: transformedCode,
  map: null
};
```

If you create a plugin that you think would be useful to others, please publish it to npm and add it to this page!