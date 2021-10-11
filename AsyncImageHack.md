# AsyncImageHack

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
