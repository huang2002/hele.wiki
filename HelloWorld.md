# Hello world

Let's say "Hello, world!":

```html
<!DOCTYPE html>
<html>

<head>
    <title>HEle-HelloWorld</title>
</head>

<body>
    <div id="root"></div>
    <script crossorigin="anonymous" src="https://unpkg.com/hele"></script>
    <script src="index.js"></script>
</body>

</html>
```

```jsx
// index.jsx
HEle.render(
    <h1>Hello, world!</h1>,
    document.getElementById('root')
);
// (Assume this file is compiled to `index.js`.)
```

This displays a heading saying "Hello, world!" on the page.

Let's go on: [Components](Components)
