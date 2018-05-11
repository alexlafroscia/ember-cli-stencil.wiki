`ember-cli-stencil` supports dynamically generating a mixin to tell Ember about any custom events that your Stencil components emit. By default, Ember only reacts to browser-provided events; you can read up more on defining Custom Events [here](http://emberjs.joefiorini.com/api/classes/Ember.Application.html#property_customEvents).

If you want to use Ember's `{{action}}` element modifier with a custom Stencil event, you'll need to apply the mixin to your Ember application:

```diff
// app/app.js
import Application from '@ember/application';
import Resolver from './resolver';
import loadInitializers from 'ember-load-initializers';
import config from './config/environment';
+ import CustomEvents from 'ember-cli-stencil/mixins/custom-events';

- const App = Application.extend({
+ const App = Application.extend(CustomEvents, {
  modulePrefix: config.modulePrefix,
  podModulePrefix: config.podModulePrefix,
  Resolver
});

loadInitializers(App, config.modulePrefix);

export default App;
```

`CustomEvents` will extend your app with a `customEvents` map built up dynamically based on your Stencil collection definitions.

## When to use this feature

If you want to be able to listen for custom events from Stencil without using the [generated Ember components][generated-ember-components] through the `{{action}}` modifier, then you'll need to leave this feature enabled.

Note that you cannot place an `{{action}}` modifier directly on a custom element in Ember versions older than 3.1.

## When to disable this feature

- If you have no elements that emit custom events, then you can disable this feature.
- If you have custom events in your components but always use the [generated Ember components][generated-ember-components] to bind to them, then you can disable this feature