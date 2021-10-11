# ImagePicker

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
