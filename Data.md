# Data

Data storage and methods for updating/accessing stored data
Contains storage for recipes, ingredient, and a relation table.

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

### `badUrlCount`

``` swift
public static var badUrlCount = 0
```

### `baseUrl`

``` swift
public static var baseUrl = "https://shop.countdown.co.nz/api/v1/products?dasFilter=Department%3B%3Bfruit-veg%3Bfalse&target=browse&page="
```

## Methods

### `setUrls()`

Takes the base of the URL and appends the page numbers
\-Returns:​ a string array of completed URLs

``` swift
public static func setUrls() -> [String] 
```

### `fillProds()`

'fillProds'  iterates through the URLs and fills the ingredients list with ingredients from countdown.
Iterates through the list of recipes and updates the relation table.

``` swift
public static func fillProds() 
```

### `addRecipe(n:method:description:Ing:Quants:Serving:Image:staples:staplesQuant:staplesPPP:)`

'addRecipe' adds a recipe to the database
Takes parameters required to fill recipe data structure
Also has parameters for staples which are for final release

``` swift
public static func addRecipe(n: String, method: String,
                                 description: String, Ing: [String],
                                 Quants: [Double],Serving: Int,
                                 Image: String,staples: [String],
                                 staplesQuant: [Int], staplesPPP: [Int]) 
```

### `priceRecipe(recNum:)`

'priceRecipe' finds the price per serve of a given recipe
\-Parameter recNum:​ the position of the recipe in the recipe list
\-Returns:​ Price per serving

``` swift
public static func priceRecipe(recNum: Int) -> Double 
```

### `getRecList()`

method to get the recipe list stored in files on device
Gets the recipe list in JSON format and decodes into array of type Recipe

``` swift
public static func getRecList() 
```

### `storeRecList()`

stores the recipe list in a JSON format in files on device

``` swift
public static func storeRecList() 
```
