# EditStepView

This is the view for editing steps within the method,
Features a textEditor for inputing a step and buttons for cancel/submit.

``` swift
struct EditStepView: View 
```

## Inheritance

`View`

## Properties

### `currentRecipe`

``` swift
@EnvironmentObject var currentRecipe: Recipe
```

### `editingStep`

``` swift
@Binding var editingStep: Bool
```

### `isNewStep`

``` swift
@State var isNewStep: Bool
```

### `currentStep`

``` swift
@Binding var currentStep: Step
```

### `stepPlaceholder`

``` swift
@State var stepPlaceholder = "Preheat oven to 180ºC..."
```

### `presentation`

``` swift
@Environment(\.presentationMode) var presentation
```

### `body`

``` swift
var body: some View 
```
