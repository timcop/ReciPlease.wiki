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

### `currentUrl`

``` swift
@State private var currentUrl: URL?
```

### `body`

``` swift
var body: some View 
```
