# MethodListView

This view displays the steps within the method.
Each step has a bullet point followed by the string for the step.
Features two buttons next to each step if the view is in edit mode.

``` swift
struct MethodListView: View 
```

## Inheritance

`View`

## Properties

### `currentRecipe`

``` swift
@StateObject var currentRecipe: Recipe
```

### `isNewStep`

``` swift
@Binding var isNewStep: Bool
```

### `currentStep`

``` swift
@Binding var currentStep: Step
```

### `editingStep`

``` swift
@Binding var editingStep: Bool
```

### `editingRecipe`

``` swift
@Binding var editingRecipe: Bool
```

### `body`

``` swift
var body: some View 
```
