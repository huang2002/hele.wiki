# Use `hele`

## Load from CDN

This is the simplest way to use `hele`. Just include the following script tag in your html file and access the APIs on the `HEle` global:

```html
<script crossorigin="anonymous" src="https://unpkg.com/hele"></script>
```

By the way, this loads the latest version of `hele`. If you want to load a specified version, add `@` and the version you want after the url. (For more infomation about the CDN, see [unpkg.com](https://unpkg.com).)

## Install from npm

You can also install the lib from npm and use it with your build tools or other libs.

```shell
npm install hele
```

## files

`dist/hele(.min).js` defines an es module and `dist/hele.umd(.min).js` defines a umd module.
