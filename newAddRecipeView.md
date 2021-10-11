# newAddRecipeView

newAddRecipeView creates a View for which to add recipes.
Lets users:​ Enter an image by calling ImagePicker, enter an ingredient/step
by calling EditIngredientView and EditStepView respectively, displays the
current ingredients and steps by calling IngredientListView and MethodListView respectively.

``` swift
struct newAddRecipeView: View 
```

Features a toggleView ToolbarToggleStyle() at the bottom of the screen to switch between
ingredient and method.

## Inheritance

`View`

## Properties

### `currentRecipe`

``` swift
@ObservedObject var currentRecipe: Recipe 
```

### `recipeModel`

``` swift
@EnvironmentObject var recipeModel: RecipeModel
```

### `presentation`

``` swift
@Environment(\.presentationMode) var presentation
```

### `isIngredient`

``` swift
@State var isIngredient = true
```

### `addingIngredient`

``` swift
@State var addingIngredient = false
```

### `isNewIngredient`

``` swift
@State var isNewIngredient = true
```

### `addingStep`

``` swift
@State var addingStep = false
```

### `currentStep`

``` swift
@State var currentStep 
```

### `isNewStep`

``` swift
@State var isNewStep = true
```

### `editingRecipe`

``` swift
@State var editingRecipe = true
```

### `showingImagePicker`

``` swift
@State private var showingImagePicker = false
```

### `inputImage`

``` swift
@State var inputImage: UIImage? 
```

### `image`

``` swift
@State var image: Image? 
```

### `isTextFieldFocused`

``` swift
@FocusState private var isTextFieldFocused: Bool
```

### `body`

``` swift
var body: some View 
```

## Methods

### `loadImage()`

``` swift
func loadImage() 
```
