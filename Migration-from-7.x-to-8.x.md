There are several breaking changes in 8th release:

# Service Locator updated to ^2.1.0
We had to drop current DI feature. It causes a lot of problems when using new JS classes.

So, previously we were able to inject services like this:

```javascript
function Module($uhr, $logger, someConfigSection) {
  this._$uhr = $uhr;
  this._$logger = $logger;
  this._config = someConfigSection || {};
}
```

And since Service Locator 2.0:

```javascript
function Module(locator) {
  this._uhr = locator.resolve('uhr');
  this._logger = locator.resolve('logger');
  this._config = locator.resolve('config').someConfigSection;
}
```

Or with classes: 
```javascript
class Module {
  consructor(locator) {
    this._uhr = locator.resolve('uhr');
    this._logger = locator.resolve('logger');
    this._config = locator.resolve('config').someConfigSection;
  }
}
```

**Also, there is no `config` parameter anymore when you register a new service in the locator. The third parameter is now `isSingleton` flag. If you specify the config object as a third parameter it would be `isSingleton=true`.**

```javascript
cat.locator.register('some', Some, config);
// will work as following
cat.locator.register('some', Some, true);
// last parameter isSingleton=true
```

# Catberry URI updated to ^3.1.x
New version of URI has methods for creating URI components such as `Authority`, `UserInfo` and `Query` and it has strict validation if values of `this.authority`, `this.userInfo` and `this.query` are instances of these classes respectively. So, if you're using several versions of catberry-uri at the same time or trying to set other values to these properties it won't work. Use these helper methods instead:

```javascript
const uri = this.$context.location.clone();
uri.authority = uri.createAuthority();
uri.authority.userInfo = uri.createUserInfo();
uri.query = uri.createQuery('some=value');
```

# Logger is a separate plugin
Now you have to install the [`catberry-logger`](https://raw.githubusercontent.com/catberry/catberry-logger) package and register it as a regular plugin. This plugin does not have any functionality except logging messages to the console. This change allows you to write adapters for any logger you want. However, all CLI templates have this logger plugin by default.

```javascript
// register it into the locator

const cat = catberry.create();
const logger = require('catberry-logger');

logger.register(cat.locator);
// since this moment Catberry writes all its log messages to the console
```

Also, you can use the logger wherever you want resolving it from the locator:
```javascript
class Component {
	constructor(locator) {
		const logger = locator.resolve('logger');
		logger.info('The coolest component has been created!');
	}
}
```

**If you don't register any logger Catberry will work with no console output and will NOT HANDLE GLOBAL EXCEPTIONS ([process uncaughtException](https://nodejs.org/api/process.html#process_event_uncaughtexception) and [window.onerror](https://developer.mozilla.org/en/docs/Web/API/GlobalEventHandlers/onerror)). That means an uncaught exception will exit the process or will stop executing the app in a browser.**

# UHR is a separate plugin
A lot of people asked to use other implementation of universal HTTP(s) request in the framework without any overhead. Now it's possible because [UHR](https://github.com/catberry/catberry-uhr) is a regular plugin since this release. For instance, you can [register](http://catberry.org/documentation#registration-of-your-own-services) the [superagent](https://github.com/visionmedia/superagent) into the locator and use it instead of UHR.
So, the same as for logger, you have to register UHR as a regular plugin now.

```javascript
// register it into the locator
const cat = catberry.create();
const uhr = require('catberry-uhr');

uhr.register(cat.locator);
```

**Several plugins like [catberry-oauth2-client](https://github.com/catberry/catberry-oauth2-client) are still using UHR resolved from the locator. So, you have to use UHR plugin with these plugins.**

# Catberry uses ES6/ES2015
You are not forced to re-write all your current applications in ES6/ES2015, they still work with ES5 approach, however, Catberry now uses [Babel](babeljs.io) when building a browser bundle and it turns out that not all libraries support compilation using Babel, for instance, [Numeral.js](numeraljs.com) does not work at all after compilation (issue https://github.com/adamwdraper/Numeral-js/issues/276).

For server-side environment Catberry does not compile modules, they are executing natively using [Node ES6 support](https://nodejs.org/en/docs/es6/).