Sometimes it can be confusing to remember how, exactly, Ember handles custom elements. Does it pass properties? Set attributes? How do you bind an event listener? Are the recommendations available in your current Ember version?

`ember-cli-stencil` provides the ability to worry less about this by generating an Ember component for each of your Stencil components. It's a thin wrapper that provides two things:

1. Passing properties from the Ember component to the underlying Stencil component
2. Setting up event listeners so you can bind Ember actions to custom Stencil events

A basic example looks something like this:

```tsx
import { Component, Prop, Event, EventEmitter } from '@stencil/core';

@Component({
  tag: 'os-modal',
  shadow: true
})
export class OSModalComponent {
  @Prop() title: string;
  @Event() close: EventEmitter;

  render() {
    return (
      <div class="background" onClick={() => this.close.emit()}>
        <div class="modal">
          { this.title ? <h1>{this.title}</h1> : undefined }
          <slot />
        </div>
      </div>
    );
  }
}
```

Say you want to use this component from Ember, binding an action to the `close` event and passing in the title. What would that look like using the generated Ember component?

```handlebars
{{#if modalVisible}}
  {{#os-modal title='Hello, world!' onClose=(action (mut modalVisible) false)}}
    This is inside the modal!
  {{/os-modal}}
{{/if}}
```

In the above example, we show the modal when `modalVisible` is `true`, and are able to provide an action to the component that will be invoked when the `close` event is fired from Stencil (in this case, the action will set `modalVisible` back to `false`, thus closing the modal again).

## On Ember 3.1+

If you are on a later version of Ember (3.1 or higher), you have better support for custom events than earlier Ember versions and may not need the generated components. In that case, you can do something like this in your application instead:

```handlebars
{{#if modalVisible}}
  <os-modal title='Hello, world!' {{action (action (mut modalVisible) false) on='close'}}>
    This is inside the modal!
  </os-modal>
{{/if}}
```

And configure `ember-cli-stencil` not to generate the components for you, since you won't need them:

```javascript
// ember-cli-build.js
let app = new EmberApp(defaults, {
  'ember-cli-stencil': {
    generateWrapperComponents: false
  }
});
```

On versions of Ember less than 3.1, the above `hbs` snippet will cause a Glimmer compilation error.