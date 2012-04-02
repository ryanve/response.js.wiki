### supported props

`"width"`|`"height"`|`"device-width"`|`"device-height"`|`"device-pixel-ratio"`

### default breakpoints

`[0, 320, 481, 641, 961, 1025, 1281]` // defaults for `"width"`|`"device-width"` based sets  (ideal for 960 grids)

`[0, 481]` // defaults for `"height"`|`"device-height"` based sets

`[1, 1.5, 2]` // defaults for `"device-pixel-ratio"` based sets (!omit trailing zeros!)


### example setups

##### create `data-min-width-0`, `data-min-width-320`, `data-min-width-481` ... :
```javascript

Response.create({ prop: "width" });

```

##### create `data-r0`, `data-r320`, `data-r481` ... :
```javascript

Response.create({ 
    prop: "width"
  , prefix: "r"
  , breakpoints: [0, 320, 481, 801, 1025] // custom breakpoints
});

```

##### create  `data-r0`, `data-r320`, `data-r481` ... and `data-src0`, `data-src320`, `data-src481` ... :
```javascript

Response.create({ 
    prop: "width"
  , prefix: "r src"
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

Response.create({ 
    prop: "device-pixel-ratio"
  , prefix: "density"
}).create(
    prop: "width"
  , prefix: "r"
);
```
