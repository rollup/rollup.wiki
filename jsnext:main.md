Right now, most libraries are distributed as one or more of the following: AMD, CommonJS, UMD, browser globals. Because of that, developers use tools that work with those legacy formats - such as [Browserify](https://github.com/substack/node-browserify) and [RequireJS](http://requirejs.org/) - which creates further incentive for library authors to use them.

What we want is for everyone to use ES6 modules! ([Here are a few reasons why they're better.](ES6-modules))

**`jsnext:main` is how we get there.**

Typically, a library will be accompanied with a `package.json` file (this is mandatory if you're publishing on npm, for example). That file will often specify a `main` property - something like this:

```js
{
  "name": "my-package",
  "version": "0.1.0",
  "main": "dist/my-package.js"
}
```

That instructs Browserify or Webpack or [insert module bundler here] to include the contents of `dist/my-package.js` - plus any dependencies it has - in your bundle when you call `require('my-package')` in your app or library.

Assuming that `my-package` was authored as ES6 modules, and that the interface is defined in `src/my-package.js`, we can include that information in `package.json` *alongside* the existing `main` field:

```js
{
  "name": "my-package",
  "version": "0.1.0",
  "main": "dist/my-package.js",
  "jsnext:main": "src/my-package.js"
}
```

Now we're cooking with gas - `my-package` continues to work for everyone using legacy module formats, but people using ES6 module bundlers such as rollup don't have to compromise. Everyone wins!


## We need your help!

The [dark days of JavaScript dependency management](https://medium.com/@trek/last-week-i-had-a-small-meltdown-on-twitter-about-npms-future-plans-around-front-end-packaging-b424dd8d367a) are coming to an end, but it won't happen by itself.

If you're writing a package, strongly consider using `jsnext:main`. And lobby (politely!) the developers of your favourite libraries to do the same thing. Once we have a critical mass, we can abandon the legacy formats once and for all, and move on to solving more interesting problems.