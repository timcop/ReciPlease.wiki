# Data

``` swift
public class Data
```

## Properties

### `recipesUnderPrice`

``` swift
public static var recipesUnderPrice: [Int] = []
```

### `Ingredients`

``` swift
public static var Ingredients: [Prod.Food] = []
```

### `RecipeList`

``` swift
public static var RecipeList: [Reci.Recipe] = []
```

### `RelationTable`

``` swift
public static var RelationTable: [(rec: Int, ingr: Int)] = []
```

### `RecipeNum`

``` swift
public static var RecipeNum = 0
```

## Methods

### `fillProds()`

``` swift
public static func fillProds()
```

### `addRecipe(n:method:description:Ing:Quants:Serving:Image:)`

``` swift
public static func addRecipe(n: String, method: String, description: String, Ing: [String],Quants: [Double],Serving: Int,Image: String)
```

### `priceRecipe(recNum:)`

``` swift
public static func priceRecipe(recNum: Int) -> Double
```
