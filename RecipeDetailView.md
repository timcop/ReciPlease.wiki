# RecipeDetailView

Displays a detailed view of the current recipe.
Features an edit button where the user is able to change the fields for their recipe.
Ingredients are displayed with IngredientListView, method is displayed with MethodListView.
Features a toggle style at the bottom for toggling between ingredients/method.

``` swift
struct RecipeDetailView: View 
```

## Inheritance

`View`

## Properties

### `colorScheme`

``` swift
@Environment(\.colorScheme) var colorScheme
```

### `recipeModel`

``` swift
@EnvironmentObject var recipeModel: RecipeModel
```

### `currentRecipe`

``` swift
@ObservedObject var currentRecipe: Recipe 
```

### `selectedRecipe`

``` swift
@StateObject var selectedRecipe: Recipe
```

### `isIngredient`

``` swift
@State var isIngredient = true
```

### `editingStep`

``` swift
@State var editingStep = false
```

### `isNewStep`

``` swift
@State var isNewStep = false
```

### `currentStep`

``` swift
@State var currentStep 
```

### `editingIngredient`

``` swift
@State var editingIngredient = false
```

### `isNewIngredient`

``` swift
@State var isNewIngredient = false
```

### `currentIngredient`

``` swift
@State var currentIngredient 
```

### `editingRecipe`

``` swift
@State var editingRecipe = false
```

### `newRecipeName`

``` swift
@State var newRecipeName = ""
```

### `showingDeleteConfirmation`

``` swift
@State var showingDeleteConfirmation = false
```

### `inputImage`

``` swift
@State var inputImage: UIImage? 
```

### `body`

``` swift
var body: some View 
```

## Methods

### `loadImage()`

When an image is selected, this selected
image is loaded into the slected recipes image field.

``` swift
func loadImage() 
```
