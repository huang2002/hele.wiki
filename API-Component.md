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

### props.children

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

## states

This is a user-defined property of a component which contains the data that may change over time. **Remember to use [`update`](#update) or [`requestUpdate`](#requestupdate) to update the states anywhere except in [`constructor`](#constructor).**

## render

```js
render()
```

This method tells the UI structure of a component and is required in all class subclassing `HEle.Component`. It should return one of the following types:

- **A virtual element** e.g. `HEle.createComponent('h1', null, 'Foo')`, `<Bar />`.
- **An array or a fragment** This means multiple elements.
- **A string or a number** Strings and numbers will be rendered as text nodes.
- **Any other value** Other values will be rendered as empty text nodes.

## constructor

```js
constructor(props)
```

**If you implement your own constructor, remember to write `super(props)` first.**

A typical constructor should be like this:

```js
constructor(props) {
    super(props);
    // Initialize the states
    this.states = { someState: initialValue };
    // Bind some methods
    this.handleEventFoo = this.handleEventFoo.bind(this);
    this.handleEventBar = this.handleEventBar.bind(this);
}
```

**This is the only place to set the states directly. You should use [`update`](#update) or [`requestUpdate`](#requestUpdate) anywhere else or the component may not act properly.**

## update

```js
update(newStates)
```

Call this method and pass new states to it to submit an update request.

Several update requests submitted in a short time may be handled by `hele` together to improve the performance. So remember that this method will not change the states immediately.

## requestUpdate

```js
requestUpdate(callback)
```

This method is similar to `update`, but it accepts a callback which will be called when the component is exactly being updated. The callback should receives the latest states and returns newer states.

A possible use case:

```jsx
class Counter extends HEle.Component {
    constructor(props) {
        super(props);
        this.states = { count: 0 };
    }
    render() {
        return <p>Count: {this.states.count}</p>;
    }
    count() {
        // This ensures that `count` is increased correctly.
        this.requestUpdate(oldStates => ({ count: oldStates.count + 1 }));
    }
}
```

## onWillMount

```js
onWillMount()
```

This method will be called before the element of a component is created. Loading resources for a component usually starts here.

## onDidMount

```js
onDidMount()
```

This method will be called after the element of a component is created. DOMs can be accessed now.

## shouldUpdate

```js
shouldUpdate(oldStates, newStates)
```

This method tells whether a component should be updated according to `oldStates` and `newStates` and will be called after all the update requests have been handled.

By default, this method use an internal method to compare the two states and returns whether they are different.

## onWillUpdate

```js
onWillUpdate(newStates)
```

This method is called before a component is updated. The return value of this method will be passed to [`onDidUpdate`](#ondidupdate), so you can take a snapshot here.

## onDidUpdate

```js
onDidUpdate(snapshot)
```

This method is called after a component is updated and receives the snapshot returned by [`onWillUpdate`](#onwillupdate).

## onWillUnmount

```js
onWillUnmount()
```

This method will be called before the element of a component is removed. Clean things of the component here.

## onDidUnmount

```js
onDidUnmount()
```

This method will be called after the element of a component is removed. The life of the component ends here.

## onUncaughtError

```js
onUncaughtError(error)
```

This method is called when one of the following methods throws an error:

- onWillMount
- onDidMount
- render
- shouldUpdate
- onWillUpdate
- onDidUpdate
- onWillUnmount
- onDidUnmount

The error will passed to this method, and by default, the method will report it to the console.

## createRef

```js
createRef(name)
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
