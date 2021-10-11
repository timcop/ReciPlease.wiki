# Recipe

Recipe object that is displayed by the app.

``` swift
class Recipe: ObservableObject, Identifiable, Codable 
```

## Inheritance

`Codable`, `Identifiable`, `ObservableObject`

## Initializers

### `init(from:)`

``` swift
required init(from decoder: Decoder) throws 
```

### `init()`

``` swift
init()
```

## Properties

### `id`

``` swift
@Published var id: UUID
```

### `name`

``` swift
@Published var name: String
```

### `method`

``` swift
@Published var method: [Step]
```

### `ingredients`

``` swift
@Published var ingredients: [Ingredient]
```

### `uiImage`

``` swift
@Published var uiImage: UIImage
```

### `cookTime`

``` swift
@Published var cookTime: String
```

### `servings`

``` swift
@Published var servings: String
```

### `currentIngredient`

``` swift
@Published var currentIngredient: Ingredient
```

## Methods

### `encode(to:)`

``` swift
func encode(to encoder: Encoder) throws 
```
