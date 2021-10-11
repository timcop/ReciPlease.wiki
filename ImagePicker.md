# ImagePicker

Allows the user to select an image from their gallery to be presented as the Recipe imgage.
Controlled by a .onTapGesture that sets showingImagePicker to true,
in the newAddRecipeView and RecipeDetailView when editing.

``` swift
struct ImagePicker: UIViewControllerRepresentable 
```

## Inheritance

`UIViewControllerRepresentable`

## Properties

### `presentationMode`

``` swift
@Environment(\.presentationMode) var presentationMode
```

### `image`

``` swift
@Binding var image: UIImage?
```

## Methods

### `makeUIViewController(context:)`

``` swift
func makeUIViewController(context: UIViewControllerRepresentableContext<ImagePicker>) -> UIImagePickerController 
```

### `updateUIViewController(_:context:)`

``` swift
func updateUIViewController(_ uiViewController: UIImagePickerController, context: UIViewControllerRepresentableContext<ImagePicker>) 
```

### `makeCoordinator()`

``` swift
func makeCoordinator() -> Coordinator 
```
