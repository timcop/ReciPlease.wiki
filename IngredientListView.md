# IngredientListView

This is the view for displaying the ingredient information.
Displays the name and quantity of the ingredient in a list, as well as
the product it's linked to if it has been linked

``` swift
struct IngredientListView: View 
```

## Inheritance

`View`

## Properties

### `currentRecipe`

``` swift
@StateObject var currentRecipe: Recipe
```

### `isNewIngredient`

``` swift
@Binding var isNewIngredient: Bool
```

### `editingIngredient`

``` swift
@Binding var editingIngredient: Bool
```

### `editingRecipe`

``` swift
@Binding var editingRecipe: Bool
```

### `body`

``` swift
var body: some View 
```
