Plugins allow you to customise Rollup's behaviour by, for example, transpiling code before bundling, or finding third-party modules in your `node_modules` folder.

* List of plugins
 * [JS transpilation plugins](#js-transpilation-plugins)
 * [JS module plugins](#js-module-plugins)
 * [Framework plugins](#framework-plugins)
 * [CSS & templating plugins](#css--templating-plugins)
 * [External file plugins](#external-file-plugins)
 * [Text replacement](#text-replacement)
 * [Linting & code QA](#linting--code-qa)
 * [Output & prettifying](#output--prettifying)
 * [Workflow plugins](#workflow-plugins)
* [Creating plugins](#creating-plugins)

## List of plugins

_**Note:** Please do not edit this page to include new plugins. Instead, please submit a Pull Request to https://github.com/rollup/awesome._

### JS transpilation plugins

These plugins affect your Javascript code, cleaning it, ensuring legacy compatibility, or converting from other language to Javascript.

* [async](https://github.com/leebyron/rollup-plugin-async) - replaces async functions with generators for use in modern browsers or most versions of node.js
* [babel](https://github.com/rollup/rollup-plugin-babel) – transpile code with Babel
* [buble](https://github.com/rollup/rollup-plugin-buble) – transpile code with Bublé (like Babel but much faster)
* [bucklescript](https://github.com/shrynx/rollup-plugin-bucklescript) - compile Reason or OCaml code via bucklescript
* [cleanup](https://github.com/aMarCruz/rollup-plugin-cleanup) – remove comments (conditionally), trim trailing spaces, compact empty lines, and normalize line endings to win/mac/unix in .js files.
* [coffee-react](https://github.com/N1kto/rollup-plugin-coffee-react) - convert `.cjsx` and `.coffee` to JS
* [coffee-script](https://github.com/lautis/rollup-plugin-coffee-script) – convert CoffeeScript to JS
* [elm](https://github.com/ulisses-alves/rollup-plugin-elm) - compile Elm to JS
* [jspicl](https://github.com/AgronKabashi/rollup-plugin-jspicl) - transpile javascript into PICO-8 lua
* [markdown](https://github.com/vijithassar/rollup-plugin-markdown) - import code from fenced code blocks in Markdown documents for lightweight [literate programming](https://en.wikipedia.org/wiki/Literate_programming)
* [nodent](https://github.com/oligot/rollup-plugin-nodent) - transpile ES2017 async/await with nodent
* [pegjs](https://github.com/cameronhunter/rollup-plugin-pegjs) - import PEG.js grammars as parsers
* [purs](https://github.com/Pauan/rollup-plugin-purs) - bundle PureScript modules
* [regenerator](https://github.com/noTruth/rollup-plugin-regenerator) - provides transforming generator and async functions with ES5 Promise based functions
* [strip-code](https://github.com/se-panfilov/rollup-plugin-strip-code) - remove parts of code based on regular expressions.
* [typescript](https://github.com/rollup/rollup-plugin-typescript) - compile TypeScript just like JavaScript
* [typescript2](https://github.com/ezolenko/rollup-plugin-typescript2) - compile TypeScript (2.0+) and have it not swallow errors

### JS module plugins

These plugins control the behaviour of modules: dependencies, imports, exports, and where to look for external modules.

* [alias](https://github.com/frostney/rollup-plugin-alias) - define aliases when bundling packages
* [amd](https://github.com/piuccio/rollup-plugin-amd) - convert AMD modules to ES6
* [async-define](https://github.com/tes/rollup-plugin-async-define) - Wraps an AMD bundle with async-define. The bundle will take care of being executed after its dependencies, even if they are loaded asynchronously.
* [bower-resolve](https://github.com/mjeanroy/rollup-plugin-bower-resolve) – use the Bower resolution algorithm with Rollup
* [cjs-es](https://github.com/eight04/rollup-plugin-cjs-es) - like commonjs but without proxy modules and reassignment tracking
* [commonjs](https://github.com/rollup/rollup-plugin-commonjs) – convert CommonJS modules to ES6
* [external-globals](https://github.com/eight04/rollup-plugin-external-globals) - replace imported bindings with a global variable.
* [force-binding](https://github.com/tehvgg/rollup-plugin-force-binding) - work between multi-entry and node-resolve to prevent duplicated imports inside bundles.
* [glob-import](https://github.com/kei-ito/rollup-plugin-glob-import) - Enables `import X from './foo/*.js'`
* [ignore](https://github.com/alexlur/rollup-plugin-ignore) - ignore modules by replacing them with an empty object
* [import-alias](https://github.com/Hedzer/rollup-plugin-import-alias) - Maps one import path to another. Allows referencing external imports as if they were internal.
* [includepaths](https://github.com/dot-build/rollup-plugin-includepaths) – provide base paths to resolve imports from
* [inject](https://github.com/rollup/rollup-plugin-inject) – detect dependencies and inject them
* [legacy](https://github.com/rollup/rollup-plugin-legacy) – add `export` declarations to legacy scripts that declare globals
* [named-directory](https://github.com/frostney/rollup-plugin-named-directory) - Provides shortcuts for colocated modules in directories
* [node-builtins](https://github.com/calvinmetcalf/rollup-plugin-node-builtins) - Allow to use Node.JS built-in packages with rollup
* [node-globals](https://github.com/calvinmetcalf/rollup-plugin-node-globals) - injects the same node globals browserify does (i.e process, Buffer, etc)
* [node-resolve](https://github.com/rollup/rollup-plugin-node-resolve) – use the Node.js module resolution algorithm (e.g. modules from `node_modules`, installed with npm)
* [node-resolve-angular](https://github.com/OasisDigital/rollup-plugin-node-resolve-angular) - Node module resolution with support for the "es2015" custom package field used by Angular 4+ to indicate ES2015-code-in-ES2015-modules.
* [paths](https://github.com/chjtx/rollup-plugin-paths) - Let you use the same variables at different directory.
* [root-import](https://github.com/mixmaxhq/rollup-plugin-root-import) - import modules by absolute path relative to entry
* [stub](https://github.com/eventualbuddha/rollup-plugin-stub) - stub module.exports at runtime
* [ts-paths](https://github.com/bitshiftza/rollup-plugin-ts-paths) – resolve modules from tsconfig paths in Rollup
* [virtual](https://github.com/rollup/rollup-plugin-virtual) - load modules from memory
* [virtual-alias](https://github.com/shanewholloway/rollup-plugin-virtual-alias) - alias dependencies using virtual modules.

### Framework plugins

Plugins for working with some well-known JS frameworks

* [angular](https://github.com/cebor/rollup-plugin-angular) - angular2 template and styles inliner
* [jsx](https://github.com/konsumer/rollup-plugin-jsx) - compile React JSX and other JSX-like components
* [ractive](https://github.com/rollup/rollup-plugin-ractive) – precompile Ractive components
* [riot](https://github.com/riot/rollup-plugin-riot) - compile Riot.js tag file
* [svelte](https://github.com/rollup/rollup-plugin-svelte) — compile Svelte components
* [vue](https://github.com/vuejs/rollup-plugin-vue) - compile Vue components
* [vue2](https://github.com/thgh/rollup-plugin-vue2) - compile Vue 2.0 components

### CSS & templating plugins

Plugins for importing CSS files or templates for templating engines.

* [collect-sass](https://github.com/nathancahill/rollup-plugin-collect-sass) - import and collect sass files, then compile in a single context
* [css-only](https://github.com/thgh/rollup-plugin-css-only) – output plain and simple CSS
* [css-porter](https://github.com/RJHwang/rollup-plugin-css-porter) - combine css import to a standalone css file
* [dustjs](https://github.com/chrisdothtml/rollup-plugin-dustjs) - import dustjs templates as modules
* [eft](https://github.com/ClassicOldSong/rollup-plugin-eft) - import and compile .eft/.ef templates with [ef.js](https://github.com/ClassicOldSong/ef.js) automatically imported, with which you can use your components directly in your project
* [ejs](https://github.com/trofima/rollup-plugin-ejs) - compile .ejs/.html templates, also load styles from ```<link>```'ed css files and put them into ```<style>``` tags (usable for web components polyfilling)
* [embed-css](https://github.com/kei-ito/rollup-plugin-embed-css) - import .css as a list of classnames and append styling to outputs
* [jst](https://github.com/btd/rollup-plugin-jst) - compile _.templates 
* [less](https://github.com/xiaofuzi/rollup-plugin-less) - import and compile less files
* [modular-css](https://github.com/tivac/modular-css#rollup) - alternative implementation of CSS Modules w/ rollup support
* [postcss](https://github.com/egoist/rollup-plugin-postcss) - compile postcss and insert to head
* [posthtml](https://github.com/tunnckoCore/rollup-plugin-posthtml) - compile posthtml
* [posthtml-template](https://github.com/Vanilla-IceCream/rollup-plugin-posthtml-template) - compile, import, & render posthtml templates as strings
* [pug](https://github.com/aMarCruz/rollup-plugin-pug) - transforms `.pug` templates in es6 modules with sourceMap support and runtime auto-import or static HTML strings.
* [pug-html](https://github.com/tycho01/rollup-plugin-pug-html) - import Pug templates as HTML strings (converts to html at build time, unlike the above)
* [reshape](https://github.com/Vanilla-IceCream/rollup-plugin-reshape) - compile, import, & render reshape templates as strings
* [sass](https://github.com/differui/rollup-plugin-sass) - import and compile sass files
* [scss](https://github.com/thgh/rollup-plugin-scss) - import and compile multiple .scss, .sass and .css files
* [stylus-css-modules](https://github.com/mtojo/rollup-plugin-stylus-css-modules) – compile Stylus and inject CSS modules
* [twig](https://github.com/fm-ph/rollup-plugin-twig) - import pre-compiled Twig.js templates
* [sass-variables](https://github.com/gmfun/rollup-plugin-sass-variables) - import scss/sass variables as javascript object

### External file plugins

Plugins for importing external files (non-JS, non-CSS) as modules.

* [file-as-blob](https://gitlab.com/IvanSanchez/rollup-plugin-file-as-blob) – import any (binary) file as a `blob:` URL
* [git-version](https://gitlab.com/IvanSanchez/rollup-plugin-git-version) - include the git branch and rev when doing `import {version} from 'package.json'`
* [glsl](https://github.com/vwochnik/rollup-plugin-glsl) - import GLSL shaders as compressed strings into code
* [glslify](https://github.com/pschroen/rollup-plugin-glslify) - import GLSL strings with [glslify](https://github.com/glslify/glslify) (a node.js-style module system for GLSL)
* [gltf](https://github.com/bengsfort/rollup-plugin-gltf) - import glTF 3d models as a uri or inlined json object
* [html](https://github.com/bdadam/rollup-plugin-html) - import html files as strings into code
* [hypothetical](https://github.com/Permutatrix/rollup-plugin-hypothetical) - import modules from an imaginary filesystem
* [image](https://github.com/rollup/rollup-plugin-image) – import JPG, PNG, GIF and SVG images
* [inline-js](https://github.com/eight04/rollup-plugin-inline-js) - import static assets at build-time. Support transformers.
* [json](https://github.com/rollup/rollup-plugin-json) – convert JSON to ES6
* [md](https://github.com/xiaofuzi/rollup-plugin-md) - import and compile markdown files
* [memory](https://github.com/TrySound/rollup-plugin-memory) - load entry from memory
* [rust](https://github.com/DrSensor/rollup-plugin-rust) - compile Rust code to be used in Javascript, either as WebAssembly or Node.js Addon
* [shader](https://github.com/hujiulong/rollup-plugin-shader) - import GLSL shaders as strings
* [spritesmith](https://github.com/linjinying/rollup-plugin-sprite) — converts set of images into a spritesheet and SASS/LESS/Stylus mixins based on spritesmith
* [string](https://github.com/TrySound/rollup-plugin-string) – import text files as strings
* [svg-sprite](https://github.com/VladShcherbin/rollup-plugin-svg-sprite) — import SVG files and extract as external SVG sprite
* [svg-to-symbol](https://github.com/fjc0k/rollup-plugin-svg-to-symbol) - import SVG files as symbol strings
* [svgo](https://github.com/porsager/rollup-plugin-svgo) - import & clean SVG files as strings
* [url](https://github.com/rollup/rollup-plugin-url) – import any (binary) file as a `data:` URL or copies the asset to a destination folder
* [vue-inline-svg](https://github.com/e-e-e/rollup-plugin-vue-inline-svg) - import SVG files as Vue components
* [wasm](https://github.com/jamen/rollup-plugin-wasm) — use WebAssembly in Rollup bundles
* [yaml](https://github.com/rollup/rollup-plugin-yaml) – import data from YAML files

### Text replacement

Plugins for replacing plain text in all kinds of text files.

* [ascii](https://github.com/mbostock/rollup-plugin-ascii) – rewrite non-ASCII characters in string literals
* [re](https://github.com/jetiny/rollup-plugin-re) – rollup replace plugin with RegExp supported
* [replace](https://github.com/rollup/rollup-plugin-replace) – replace occurrences of a set of strings

### Linting & code QA

Plugins for helping with code quality, and to remove debug/test/assertion code when bundling.

* [analyzer](https://github.com/doesdev/rollup-plugin-analyzer) - see what's bloating your bundle, treeshaking stats, and other metrics
* [eslint](https://github.com/TrySound/rollup-plugin-eslint) - verify entry and imported scripts
* [eslint-bundle](https://github.com/nikolay-borzov/rollup-plugin-eslint-bundle) - verify (and fix) bundled code with ESLint.
* [flow](https://github.com/leebyron/rollup-plugin-flow) - remove Flow type annotations
* [flow-entry](https://github.com/swansontec/rollup-plugin-flow-entry) - make your library's Flow types available to users
* [istanbul](https://github.com/artberri/rollup-plugin-istanbul) – Instruments code for code coverage with Istanbul
* [sass-lint](https://github.com/kopacki/rollup-plugin-sass-lint) - verify imported scss files
* [strip](https://github.com/rollup/rollup-plugin-strip) – remove `debugger` statements and functions like `console.log`
* [stylint](https://github.com/sandark7/rollup-plugin-stylint) - verify entry stylus files
* [unassert](https://gitlab.com/IvanSanchez/rollup-plugin-unassert) - remove assertion calls via [Unassert](https://github.com/unassert-js/unassert)

### Output & prettifying

These plugins control the final output of the bundle, or how Rollup looks like while it's bundling.

* [browsersync](https://github.com/4lejandrito/rollup-plugin-browsersync) – serves your bundle via [Browsersync](https://browsersync.io/)
* [bundleutils](https://github.com/pschroen/rollup-plugin-bundleutils) - a set of functions commonly used after tree shaking, timestamp, singletons, unexport, babel and uglify
* [clear](https://github.com/DongShelton/rollup-plugin-clear) - clear the output directory
* [copy-assets](https://github.com/bengsfort/rollup-plugin-copy-assets) - copies specified assets into your output directory
* [cpy](https://github.com/shrynx/rollup-plugin-cpy) - easily copy files and folders
* [delete](https://github.com/vladshcherbin/rollup-plugin-delete) - delete files and folders
* [espruino](https://github.com/joakim/rollup-plugin-espruino) - send code to [Espruino](http://www.espruino.com) devices
* [filesize](https://github.com/ritz078/rollup-plugin-filesize) - show file size of the bundle in the cli
* [generate-html-template](https://github.com/bengsfort/rollup-plugin-generate-html-template) - generate html file with your bundle included, based on a template
* [generate-package-json](https://github.com/VladShcherbin/rollup-plugin-generate-package-json) - generate `package.json` file with packages from your bundle
* [google-closure-compiler](https://github.com/camelaissani/rollup-plugin-closure-compiler-js) - removes dead code and rewrites and minimizes what's left
* [gzip](https://github.com/kryops/rollup-plugin-gzip) - create a compressed `.gz` artifact for your bundle
* [hash](https://github.com/phamann/rollup-plugin-hash) – generate output files with unique hashes
* [hashbang](https://github.com/egoist/rollup-plugin-hashbang) - preserve hashbang and make output file executable
* [license](https://github.com/mjeanroy/rollup-plugin-license) – add a license banner, including 3rd party licenses
* [livereload](https://github.com/thgh/rollup-plugin-livereload) – refresh the page when your bundle changes
* [minify](https://www.npmjs.com/package/rollup-plugin-minify-es) - just minify the bundle (es6 content)
* [prettier](https://github.com/mjeanroy/rollup-plugin-prettier) - run prettier on the final bundle
* [prettyuglify](https://github.com/lwiseman/rollup-plugin-prettyuglify) - minify generated bundle into the shape of an SVG's paths
* [progress](https://github.com/jkuri/rollup-plugin-progress) - show current build progress
* [rebase](https://github.com/sebastian-software/rollup-plugin-rebase) - copies and adjusts asset references to new relative location in destination folder
* [serve](https://github.com/thgh/rollup-plugin-serve) – serve your bundle just like webpack-dev-server
* [static-site](https://gitlab.com/thekelvinliu/rollup-plugin-static-site) - generate html out of thin air (or with any templating engine) for your static site bundle, kinda like html-webpack-plugin
* [shift-header](https://github.com/jacksonrayhamilton/rollup-plugin-shift-header) - shift a "comment header" to the top of a bundle
* [uglify](https://github.com/TrySound/rollup-plugin-uglify) - minify & uglify generated bundle

### Workflow plugins

Plugins for controlling the Rollup workflow itself.

* [auto-transform](https://github.com/calvinmetcalf/rollup-plugin-auto-transform) – applies Browserify transforms automatically based on a key in the package.json, just like Browserify does
* [browserify-transform](https://github.com/lautis/rollup-plugin-browserify-transform) – use Browserify transforms as plugins
* [conditional](https://github.com/AgronKabashi/rollup-plugin-conditional) – Conditionally execute rollup plugins
* [execute](https://github.com/audinue/rollup-plugin-execute) - Execute shell command(s) sequentially when the bundle is generated.
* [graph](https://github.com/ondras/rollup-plugin-graph) – Generates module dependencies graph, using the DOT language
* [html-entry](https://github.com/leogr/rollup-plugin-html-entry) – allows to use `<script>`s in HTML files as 'entry points'
* [jscc](https://github.com/aMarCruz/rollup-plugin-jscc) – Conditional compilation (and declaration of ES6 imports) for rollup
* [make](https://github.com/btmorex/rollup-plugin-make) - Build dependency files suitable for make
* [multi-entry](https://github.com/eventualbuddha/rollup-plugin-multi-entry) – allows multiple 'entry points' instead of just one
* [notify](https://github.com/MikeKovarik/rollup-plugin-notify) – display rollup errors as system notifications
* [sourcemaps](https://github.com/maxdavidson/rollup-plugin-sourcemaps) – load external source maps from sourceMappingURLs
* [vinyl](https://github.com/operandom/rollup-plugin-vinyl) - import from [Vinyl](https://github.com/gulpjs/vinyl) files
* [visualizer](https://github.com/btd/rollup-plugin-visualizer) - visualize your bundle and analyze dependencies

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
* `transformChunk` (formerly `transformBundle`) – a `( source, outputOptions, chunk ) => code | { code, map}` chunk transformer function called for each Rollup output chunk file; you can also return a Promise. If you return `null`, no transformations will be applied.
* `generateBundle` (formerly `onwrite` and `ongenerate`) - a `( outputOptions, bundle, isWrite ) => void` function hook called when `bundle.generate()` or `bundle.write()` is being executed; you can also return a Promise. `bundle` provides the full list of files being written or generated along with their details. 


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