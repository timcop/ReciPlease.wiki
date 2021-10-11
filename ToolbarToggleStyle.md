# ToolbarToggleStyle

Has two buttons for ingredients and method.
When either is pressed a horizontal bar moves below the button showing it's active,
the parent view listens to $isIngredient and displays either the IngredientListView or MethodListView
depending on it's value.

``` swift
struct ToolbarToggleStyle: ToggleStyle 
```

## Inheritance

`ToggleStyle`

## Properties

### `colorScheme`

``` swift
@Environment(\.colorScheme) var colorScheme
```

## Methods

### `makeBody(configuration:)`

``` swift
func makeBody(configuration: Configuration) -> some View 
```
