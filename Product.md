# Product

Countdown product struct which conforms to the JSON format of retrieved countdown products.

``` swift
struct Product:Identifiable, Codable 
```

## Inheritance

`Codable`, `Identifiable`

## Properties

### `id`

``` swift
let id 
```

### `type`

``` swift
let type: String
```

### `name`

``` swift
let name: String
```

### `barcode`

``` swift
let barcode: String
```

### `brand`

``` swift
let brand: String
```

### `unit`

``` swift
let unit: String
```

### `img`

``` swift
let img: Img
```

### `priceDetails`

``` swift
let priceDetails: PriceDetails
```

### `sizeDetails`

``` swift
let sizeDetails: SizeDetails
```
