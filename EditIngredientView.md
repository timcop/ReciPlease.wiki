# EditIngredientView

Displays the edit ingredient view which has fields:​ name, unit and quantity.
Features a button to search for a product and link it to the ingredient.

``` swift
struct EditIngredientView: View 
```

## Inheritance

`View`

## Properties

### `currentRecipe`

``` swift
@EnvironmentObject var currentRecipe: Recipe
```

### `editingIngredient`

``` swift
@Binding var editingIngredient: Bool
```

### `isNewIngredient`

``` swift
@State var isNewIngredient: Bool
```

### `presentation`

``` swift
@Environment(\.presentationMode) var presentation
```

### `body`

``` swift
var body: some View 
```
