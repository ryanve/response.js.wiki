### Supported Props

`"width"`|`"height"`|`"device-width"`|`"device-height"`|`"device-pixel-ratio"`

### Default Breakpoints

`[0, 320, 481, 641, 961, 1025, 1281]` // defaults for `"width"`|`"device-width"` based sets  (ideal for 960 grids)

`[0, 481]` // defaults for `"height"`|`"device-height"` based sets

`[1, 1.5, 2]` // defaults for `"device-pixel-ratio"` based sets (!omit trailing zeros!)


### Example Setups

```javascript

// EXAMPLE: create data-min-width-0, data-min-width-320, data-min-width-481...
Response.create({ prop: "width" });

```
```javascript

// EXAMPLE: create data-r0, data-r320, data-r481...
Response.create({ 
    prop: "width"
  , prefix: "r"
  , breakpoints: [0, 320, 481, 801, 1025] // custom breakpoints
});

```
```javascript

// EXAMPLE: create  data-r0, data-r320, data-r481... *AND* data-src0, data-src320, data-src481...
Response.create({ 
    prop: "width"
  , prefix: "r src"
});
```
```javascript

// EXAMPLE: create data-min-device-width-0, data-min-device-width-320, data-min-device-width-r481 ...
Response.create({ 
    prop: "device-width"
  , lazy: true // enable lazyloading
});
```

