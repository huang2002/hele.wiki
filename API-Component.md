# HEle.Component

To define a component class, just subclass `HEle.Component`: ([`render`](#render) is the only method you must implement, that is, all the other methods describled on this page are optional.)

```jsx
class MyComponent extends HEle.Component {
    render() {
        return <h1>This is my component!</h1>;
    }
}
```

Or try [`hele-create-class`](https://www.npmjs.com/package/hele-create-class).

## props

This is an readonly property of a component that tells the properties of the component.

For example,

```jsx
class Greeting extends HEle.Component {
    render() {
        return <h1>Hello, {this.props.target}!</h1>;
    }
}
HEle.render(
    <Greeting target="HEle" />,
    document.getElementById('div#root')
);
```

will result in:

```html
<div id="root">
    <h1>Hello, HEle!</h1>
</div>
```

### children

This is a special property on `props` standing for the children of a component:

```jsx
class Wrapper extends HEle.Component {
    render() {
        return (
            <div>
                <h1>These are my children:</h1>
                {this.props.children}
            </div>
        );
    }
}
HEle.render(
    (
        <Wrapper>
            <p>Child 0</p>
            <p>Child 1</p>
            <p>Child 2</p>
        </Wrapper>
    ),
    document.getElementById('root')
);
```

## state

This is a user-defined property of a component which contains the data that may change over time. **Remember to use [`update`](#update) or [`requestUpdate`](#requestupdate) to update the state anywhere except in [`constructor`](#constructor).**

## context

This property stands for the context of a component. For more information about this, see [Context](Context).

## render

```js
render(): any;
```

This method tells the UI structure of a component and is required in all class subclassing `HEle.Component`. It should return one of the following types:

- **A virtual element** e.g. `HEle.createComponent('h1', null, 'Foo')`, `<Bar />`.
- **An array or a fragment** This means multiple elements.
- **A string or a number** Strings and numbers will be rendered as text nodes.
- **Any other value** Other values will be rendered as empty text nodes.

## constructor

```js
constructor(props, context);
```

**If you implement your own constructor, remember to write `super(props, context);` first.**

A typical constructor should be like this:

```js
constructor(props, context) {
    super(props, context);
    // Initialize the state
    this.state = { someState: initialValue };
    // Bind some methods
    this.handleEventFoo = this.handleEventFoo.bind(this);
    this.handleEventBar = this.handleEventBar.bind(this);
}
```

**This is the only place to set the state directly. You should use [`update`](#update) or [`requestUpdate`](#requestUpdate) anywhere else or the component may not act properly.**

## update

```ts
update(newState): this;
```

Call this method to it to submit an update request.

If both the old state and the new one are normal objects(e.g.`{ foo: 'bar' }`), then they will be combined, otherwise, the new one will replace the old one.

Several update requests submitted in one tick will be handled by `hele` together to improve the performance. So remember that this method will not change the state immediately.

## requestUpdate

```ts
requestUpdate(callback): this;
```

This method is similar to [`update`](#update), but it accepts a callback which will be called when the component is exactly being updated. The callback should receives the latest `state` and updates the it or returns a new one to replace it.

Please note that the `state` parameter is a shallow copy of the original one, so `state.foo++` is okay while `state.foo.bar++` will lead to a bug. If you want to modify some deep properties, please return a new state to replace the old one.

A possible use case:

```jsx
class Counter extends HEle.Component {
    constructor(props, context) {
        super(props, context);
        this.state = { count: 0 };
    }
    render() {
        return <p>Count: {this.state.count}</p>;
    }
    count() {
        // This ensures that `count` is increased correctly.
        this.requestUpdate(state => { 
            state.count++;
        });
    }
}
```

## forceUpdate

```ts
forceUpdate(newState?): this;
```

This method is also similar to [`update`](#update) except that it forces a component to update.

## onWillMount

```ts
onWillMount(): void;
```

This method will be called before the element of a component is created. Loading resources for a component usually starts here.

## onDidMount

```ts
onDidMount(): void;
```

This method will be called after the element of a component is created. DOMs can be accessed now.

## shouldUpdate

```ts
shouldUpdate(oldState, newState): boolean;
```

This method tells whether a component should be updated according to `oldState` and `newState` and will be called after all the update requests have been handled.

By default, this method use an internal method to compare the two states and returns whether they are different.

## onWillUpdate

```ts
onWillUpdate(newState): Snapshot;
```

This method is called before a component is updated. The return value of this method will be passed to [`onDidUpdate`](#ondidupdate), so you can take a snapshot here.

## onDidUpdate

```ts
onDidUpdate(snapshot): void;
```

This method receives the snapshot returned by [`onWillUpdate`](#onwillupdate) and is called after a component is updated.

## onWillUnmount

```ts
onWillUnmount(): void;
```

This method will be called before the element of a component is removed. Clean things of the component here.

## onDidUnmount

```ts
onDidUnmount(): void;
```

This method will be called after the element of a component is removed. The life of the component ends here.

## onCaughtError

```ts
onCaughtError(error): void;
```

This method is called when an error is thrown in one of the following methods:

- onWillMount
- onDidMount
- render
- shouldUpdate
- onWillUpdate
- onDidUpdate
- onWillUnmount
- onDidUnmount

The error will be passed to this method and by default the method will throw it to let it be caught by the parent.

## createRef

```ts
createRef(name): Reference;
```

This method returns the [reference](API#reference) stored in [`refs`](#refs) according to `name`. If it doesn't exist, then a new one will be created, stored and returned.

## refs

A map which stores the references created by [`createRef`](#createRef).

## defaultProps

This is a static property of a component constructor that tells the default values for props.

For instance:

```js
class SomeComponent extends HEle.Component {
    // ...
}
SomeComponent.defaultProps = {
    someProp: defaultValue
};
```
