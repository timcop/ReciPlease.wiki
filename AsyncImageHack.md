# AsyncImageHack

Loads an image from a URL -  In the countdown website returns a URL for a certain product image

``` swift
struct AsyncImageHack<Content> : View where Content : View 
```

## Inheritance

`View`

## Properties

### `url`

``` swift
let url: URL?
```

### `content`

``` swift
@ViewBuilder let content: (AsyncImagePhase) -> Content
```

### `body`

``` swift
var body: some View 
```
