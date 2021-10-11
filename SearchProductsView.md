# SearchProductsView

Navigated to from EditIngredientView() with some searchText.
Searches the www.countdown.co.nz api for a product(s) containing the search text.
The returned products are then displayed as a List, with onTapGesture setting the currentIngredient.product
to the product tapped on.

``` swift
struct SearchProductsView: View 
```

## Inheritance

`View`

## Properties

### `currentRecipe`

``` swift
@StateObject var currentRecipe: Recipe
```

### `productsModel`

``` swift
var productsModel 
```

### `products`

``` swift
@State private var products 
```

### `hasSearched`

``` swift
@State var hasSearched = false
```

### `searchText`

``` swift
@Binding var searchText: String
```

### `presentation`

``` swift
@Environment(\.presentationMode) var presentation
```

### `body`

``` swift
var body: some View 
```
