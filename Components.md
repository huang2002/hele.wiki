# Components

Components are the blocks of an app. Here is an introduction to the idea of components:

## Component factory

The simplest way to define a component is to write a function like this:

```jsx
function Greeting(props) {
    return <h1>Hi, {props.target}!</h1>;
}
```

A component factory receives props and returns an element. Component factories are usually used to create simple components.

## Component class

You can also use a class to define a component:

```jsx
class Greeting extends HEle.Component {
    render() {
        return <h1>Hi, {this.props.target}!</h1>;
    }
}
```

Class components are usually used to create complex components because they have [something](StatesAndHooks) special.
