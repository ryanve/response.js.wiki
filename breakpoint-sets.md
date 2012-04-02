### supported props

`"width"`|`"height"`|`"device-width"`|`"device-height"`|`"device-pixel-ratio"`

### default breakpoints

`[0, 320, 481, 641, 961, 1025, 1281]` // defaults for `"width"`|`"device-width"` based sets  (ideal for 960 grids)

`[0, 481]` // defaults for `"height"`|`"device-height"` based sets

`[1, 1.5, 2]` // defaults for `"device-pixel-ratio"` based sets (!omit trailing zeros!)

### example setups

Breakpoint sets can be created using `Response.create(options)` where `options` is an object (or array or objects) specifying options for the set(s).  `Response.create(options)` can be called directly in JavaScript or implicitly by placing JSON in a data attribute on your `<body>` tag. Either way, each `options` object represents a breakpoint set. An array of objects allows you to create multiple sets at once. The advantage to using JSON is that is does not require any additional JavaScript to implement and is slightly easier to maintain. (Tip: you can validate JSON [here](http://jsonlint.com).) The examples below show examples of both:

#### example 1
**create** `data-min-width-0`, `data-min-width-320`, `data-min-width-481` ... :

```javascript

Response.create({ 
    prop: "width" 
});

```
same setup in JSON:
```html

<body data-responsejs='{
    "create": [
        { "prop": "width" }
    ]}'
>
```

##### create `data-r0`, `data-r320`, `data-r481` ... :
```javascript

Response.create({ 
    prop: "width" // property to base tests on
  , prefix: "r" // custom prefix
  , breakpoints: [0, 320, 481, 801, 1025] // custom breakpoints
});

```

##### create  `data-r0`, `data-r320`, `data-r481` ... and `data-src0`, `data-src320`, `data-src481` ... :
```javascript

Response.create({ 
    prop: "width" // property to base tests on
  , prefix: "r src" // custom aliased prefixes
  , breakpoints: [0, 320, 481, 801, 1025] // custom breakpoints
});
```

##### create `data-min-device-width-0`, `data-min-device-width-320`, `data-min-device-width-r481` ... :
```javascript

Response.create({ 
    prop: "device-width"
  , lazy: true // enable lazyloading
});
```
##### create `data-density1`, `data-density1.5`, `data-density2` ... and `data-r0`, `data-r320`, `data-r481` ... :
```javascript

Response.create([{ 
    prop: "device-pixel-ratio"
  , prefix: "density"
}, {
    prop: "width"
  , prefix: "r"
]);
```