# Assets Management
The only thing which breaks backwards compatibility is the assets management.

If you store assets of your component in `your-component/assets` directory Catberry 4.x.x copies it content to `./public/assets/your-component` directory on every `bundle.js` build.

But Catberry 5.x.x does not do such things.

Instead, [Catberry 5.0.0](https://github.com/catberry/catberry/releases/tag/5.0.0) exposes the [API for 3rd party plugins](https://github.com/catberry/catberry/blob/5.0.0/docs/index.md#plugin-api) and offers the plugin [catberry-assets](https://github.com/catberry/catberry-assets) that manages all the things related to components' assets. So, you just need to use the plugin.

# Plugins and Other Modules
Also, you should update minimal versions of modules you might use in your project.

* catberry-cli@5.0.0
* catberry-jade@1.1.2
* catberry-handlebars@1.0.4
* catberry-l10n@4.0.0
* catberry-l10n-dust-helper@1.0.2
* catberry-l10n-handlebars-helper@1.0.2
* catberry-oauth2-client@2.0.5