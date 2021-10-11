# RecipeCardScrollView

Shows the recipes in a horizontal scrolling list with searchText
to filter out recipes if desired. Tapping on a recipe will take you to the RecipeDetailView() of that
recipe.

``` swift
struct RecipeCardScrollView: View 
```

## Inheritance

`View`

## Properties

### `searchText`

``` swift
@Binding var searchText: String
```

### `recipeModel`

``` swift
@EnvironmentObject var recipeModel: RecipeModel
```

### `body`

``` swift
var body: some View 
```
