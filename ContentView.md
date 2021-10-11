# ContentView

ContentView is the root view of the View heirarchy.
Features a horizontal scrolling list of recipes with a search bar,
a random button which takes you to a random RecipeDetailView()
and a "Add recipe" button which navigates to "newAddRecipeView()"

``` swift
struct ContentView: View 
```

## Inheritance

`View`

## Properties

### `recipeModel`

``` swift
@EnvironmentObject var recipeModel:RecipeModel
```

### `searchText`

``` swift
@State var searchText: String = ""
```

### `searching`

``` swift
@State var searching = false
```

### `randomRecipeIdx`

``` swift
@State var randomRecipeIdx: Int = 0
```

### `loadedRecipes`

``` swift
@State var loadedRecipes: [Recipe] = []
```

### `body`

``` swift
var body: some View 
```
