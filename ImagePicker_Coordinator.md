# ImagePicker.Coordinator

``` swift
class Coordinator: NSObject, UINavigationControllerDelegate, UIImagePickerControllerDelegate 
```

## Inheritance

`NSObject`, `UIImagePickerControllerDelegate`, `UINavigationControllerDelegate`

## Initializers

### `init(_:)`

``` swift
init(_ parent: ImagePicker) 
```

## Properties

### `parent`

``` swift
let parent: ImagePicker
```

## Methods

### `imagePickerController(_:didFinishPickingMediaWithInfo:)`

``` swift
func imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey: Any]) 
```
