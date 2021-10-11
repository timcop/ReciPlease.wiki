# RecipeModel

Recipe Model that contains all recipes and current selected recipe.

``` swift
class RecipeModel: ObservableObject, Codable 
```

## Inheritance

`Codable`, `ObservableObject`

## Initializers

### `init()`

``` swift
init() 
```

### `init(from:)`

``` swift
required init(from decoder: Decoder) throws 
```

## Properties

### `recipes`

``` swift
@Published var recipes: [Recipe]
```

### `selectedRecipe`

``` swift
@Published var selectedRecipe: Recipe
```

## Methods

### `encode(to:)`

``` swift
func encode(to encoder: Encoder) throws 
```

### `getRecList()`

``` swift
public func getRecList() -> [Recipe]
```

### `storeRecList(recs:)`

``` swift
public func storeRecList(recs: [Recipe])
```
