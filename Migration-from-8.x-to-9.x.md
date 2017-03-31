# Bundle building system has changed

Using Catberry 8.x you probably had a script tag like this:

```html
<script src="/public/bundle.js"></script>
```

Since Catberry 9 there are 2 JavaScript bundle files, so you have to change it to:

```html
<script src="/public/externals.js"></script>
<script src="/public/app.js"></script>
```
`externals.js` - contains everything you have in the `node_modules` directory including Catberry itself. It's supposed to be placed on CDN during deployment. This file changes only when you change your `node_modules`, so you can deploy a smaller `app.js` with your application and keep the previous `externals.js`
`app.js` - contains files from your projects like components, stores, routes, etc.

Additionally, there are some changes in config parameter names and events:

Instead of `bundleFilename` there are 2 following parameters now:
* `appBundleFilename` – the name of the browser bundle file for the app (`app.js` by default).
* `externalsBundleFilename` – the name of the browser bundle file for external libraries (any required library from `node_modules` directory) (`externals.js` by default).

For details, have a look at the [docs](https://github.com/catberry/catberry/blob/master/docs/index.md#config).

Also, new events were introduced:

* `appBundleBuilt` - the browser bundle for the app is built
* `externalsBundleBuilt` - the browser bundle for externals is built
* `appBundleChanged` - the browser bundle was changed
* `appDefinitionsBuilt` - the app definitions file is built

For details, have a look at the [docs](https://github.com/catberry/catberry/blob/master/docs/index.md#event-names-and-arguments).

# New interface for template providers

Now it's possible to register `handlebars`, `pug` and `dust` at the same time and have some components written in `handlebars`, others in `pug`, etc. In fact, you can even use `handlebars` for a main template and `pug` for an error template inside the same component, for example.

But this change introduced some new methods that have to be implemented by template providers. The official supported template providers have been updated already and would not cause any problem but if you're using your own or 3rd party one, you have to update the interface adding methods from this spec https://github.com/catberry/catberry/issues/245

# Removed `sendBroadcastAction` from the context object

This method is considered to be unsafe and was introduced when there was no store dependency feature. Please use either `setDependency` or `sendAction` methods instead.

# Node < 6.10 is not supported anymore

Due to focusing on the new ES2015 syntax we gradually drop support for Node versions that don't support certain features.

# IE < 11 is not supported anymore (but it's possible)

First of all, it's about client-side code only, server rendering is not affected.

Catberry switched to [babel-preset-env](https://github.com/babel/babel-preset-env) and [babili](https://github.com/babel/babili) and we decided to generate better code for a browser bundle using these tools and once ES2015 is supported in all modern browsers we will generate minified ES2015 without transformations to ES5.

If you still need support for older browsers it's still possible to override Catberry's preferences with a `.babelrc` file in your project but we're not taking responsibility for any consequences.

# New major versions of Catberry packages

You have to use following versions of packages with Catberry 9:
* `catberry-logger` ^2.0.0
* `catberry-handlebars` ^3.1.0
* `catberry-pug` ^1.1.0
* `catberry-dust` ^5.0.0