# States & Hooks

A component class instance have its states and lifecycle hooks. Let's see an example to learn what they are:

```jsx
// A clock component is defined here:
class Clock extends HEle.Component {

    constructor(props) {
        super(props);
        // Initialize the `states` property:
        this.states = {
            date: new Date()
        };
    }

    // This is a lifecycle hook:
    onWillMount() {
        // Setup a timer here:
        this.timer = setInterval(() => {
            // Update the `states` property by calling `update`:
            this.update({
                date: new Date()
            });
        });
    }

    render() {
        // Render the time:
        return <p>{ this.states.date.toString() }</p>;
    }

    // Another lifecycle hook:
    onWillUnmount() {
        // Destroy the timer:
        clearInterval(this.timer);
    }

}

// Render a clock:
HEle.render(
    <Clock />,
    document.getElementById('root')
);
```

For more detailed information, see [API-Component](API-Component).

(TBC)
