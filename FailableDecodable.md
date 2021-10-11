# FailableDecodable

``` swift
struct FailableDecodable<Base : Codable> : Codable, Identifiable 
```

## Inheritance

`Codable`, `Identifiable`

## Initializers

### `init(from:)`

``` swift
init(from decoder: Decoder) throws 
```

## Properties

### `id`

``` swift
let id 
```

### `base`

``` swift
let base: Base?
```
