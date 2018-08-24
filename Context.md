# Context

Sometimes you have to pass the same prop to several components. `Context` makes it easier: just wrap them with a context component, pass a `value` prop to it and components will be able to get the value via their `context`s.

For example:

```jsx
class ThemedHeader extends HEle.Component {
    render() {
        // A class component can access its
        // context via its `context` property:
        return (
            <header style={{ color: this.context.color }}>{props.children}</header>
        );
    }
}

function ThemedFooter(props, context) {
    // A component factory can access its
    // context via its second parameter:
    return <footer style={{ color: context.color }}>{props.children}</footer>;
}

// This is the theme:
const theme = {
    color: 'blue'
};

// Pass the theme as the context:
HEle.render(
    (
        <HEle.Context value={theme}>
            <ThemedHeader>I got the theme!</ThemedHeader>
            <ThemedFooter>Me too!</ThemedFooter>
        </HEle.Context>
    ),
    document.getElementById('root')
);
```

Context components can also be nested and each descendant one will mix its `value` with its `context` using `Object.assign`.

So,

```jsx
function LogContext(props, context) {
    console.log(context);
    return null;
}

const { Context } = HEle;

<Context value={{ hello: 'world', name: 'Cathy' }}>
    <Context value={{ foo: 'bar', name: 'Peter' }}>
        <LogContext />
    </Context>
</Context>
```

prints:

```js
{ hello: 'world', foo: 'bar', name: 'Peter' }
```

In addition, the `value` prop is stored as the `state` of each context component, so if you want to update the `value`, just update the `context` like this:

```jsx
class App extends HEle.Component {
    updateContext(newValue) {
        this.refs.get('context').update(newValue);
    }
    render() {
        return (
            <Context value={/* ... */} ref={this.createRef('context')}>
                {/* ... */}
            </Context>
        );
    }
}
```

By the way, nodes can also get their contexts via their `context` properties.
