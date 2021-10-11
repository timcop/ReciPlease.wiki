# Types

  - [Recipe](./Recipe):
    Recipe object that is displayed by the app.
  - [RecipeModel](./RecipeModel):
    Recipe Model that contains all recipes and current selected recipe.
  - [ImagePicker.Coordinator](./ImagePicker_Coordinator)
  - [Product.CodingKeys](./Product_CodingKeys)
  - [Img.CodingKeys](./Img_CodingKeys)
  - [FetchError](./FetchError)
  - [Recipe.CodingKeys](./Recipe_CodingKeys)
  - [RecipeModel.CodingKeys](./RecipeModel_CodingKeys)
  - [FailableDecodable](./FailableDecodable)
  - [ProductsResponse](./ProductsResponse)
  - [ProductRef](./ProductRef)
  - [Product](./Product):
    Countdown product struct which conforms to the JSON format of retrieved countdown products.
  - [Img](./Img):
    struct to deal with product images.
  - [PriceDetails](./PriceDetails):
    Price details of product.
  - [SizeDetails](./SizeDetails):
    Size details of product.
  - [Ingredient](./Ingredient):
    Ingredient object that can be added to Recips.
  - [Step](./Step):
    Step object that can be added to a Recipe.
  - [ReciPleaseApp](./ReciPleaseApp)
  - [LoadingView](./LoadingView)
  - [ContentView](./ContentView):
    ContentView is the root view of the View heirarchy.
    Features a horizontal scrolling list of recipes with a search bar,
    a random button which takes you to a random RecipeDetailView()
    and a "Add recipe" button which navigates to "newAddRecipeView()"
  - [RandomRecipeView](./RandomRecipeView):
    Navigates to RecipeDetailView with a random recipe.
  - [RecipeCardScrollView](./RecipeCardScrollView):
    Shows the recipes in a horizontal scrolling list with searchText
    to filter out recipes if desired. Tapping on a recipe will take you to the RecipeDetailView() of that
    recipe.
  - [RecipeCardTextViewModifier](./RecipeCardTextViewModifier):
    Modifies the text box found in RecipeCardScrollView()
  - [GrowingButton](./GrowingButton):
    Growing button ButtonStyle
  - [ContentView\_Previews](./ContentView_Previews)
  - [EditIngredientView](./EditIngredientView):
    Displays the edit ingredient view which has fields: name, unit and quantity.
    Features a button to search for a product and link it to the ingredient.
  - [EditStepView](./EditStepView):
    This is the view for editing steps within the method,
    Features a textEditor for inputing a step and buttons for cancel/submit.
  - [ImagePicker](./ImagePicker):
    Allows the user to select an image from their gallery to be presented as the Recipe imgage.
    Controlled by a .onTapGesture that sets showingImagePicker to true,
    in the newAddRecipeView and RecipeDetailView when editing.
  - [IngredientListView](./IngredientListView):
    This is the view for displaying the ingredient information.
    Displays the name and quantity of the ingredient in a list, as well as
    the product it's linked to if it has been linked
  - [MethodListView](./MethodListView):
    This view displays the steps within the method.
    Each step has a bullet point followed by the string for the step.
    Features two buttons next to each step if the view is in edit mode.
  - [PictureView](./PictureView):
    View that easily fornats the images selected by the user.
  - [RecipeDetailView](./RecipeDetailView):
    Displays a detailed view of the current recipe.
    Features an edit button where the user is able to change the fields for their recipe.
    Ingredients are displayed with IngredientListView, method is displayed with MethodListView.
    Features a toggle style at the bottom for toggling between ingredients/method.
  - [ToolbarToggleStyle](./ToolbarToggleStyle):
    Has two buttons for ingredients and method.
    When either is pressed a horizontal bar moves below the button showing it's active,
    the parent view listens to $isIngredient and displays either the IngredientListView or MethodListView
    depending on it's value.
  - [RecipeDetailView\_Previews](./RecipeDetailView_Previews)
  - [SearchBar](./SearchBar):
    Custom search bar used within ContentView()
  - [SearchProductsView](./SearchProductsView):
    Navigated to from EditIngredientView() with some searchText.
    Searches the www.countdown.co.nz api for a product(s) containing the search text.
    The returned products are then displayed as a List, with onTapGesture setting the currentIngredient.product
    to the product tapped on.
  - [AsyncImageHack](./AsyncImageHack):
    Loads an image from a URL -  In the countdown website returns a URL for a certain product image
  - [newAddRecipeView](./newAddRecipeView):
    newAddRecipeView creates a View for which to add recipes.
    Lets users: Enter an image by calling ImagePicker, enter an ingredient/step
    by calling EditIngredientView and EditStepView respectively, displays the
    current ingredients and steps by calling IngredientListView and MethodListView respectively.
  - [newAddRecipeView\_Previews](./newAddRecipeView_Previews)

# Global Functions

  - [getProducts(searchTerm:​)](./getProducts\(searchTerm_\))
  - [completionHandler(value:​)](./completionHandler\(value_\))
  - [rotateImage(image:​)](./rotateImage\(image_\)):
    If an image is the wrong orientation when it is loaded from core date the
    rotateImage function corrects the orientation.

# Global Variables

  - [screenSize](./screenSize)
  - [screenWidth](./screenWidth)
  - [screenHeight](./screenHeight)

# Extensions

  - [Image](./Image)
  - [KeyedDecodingContainer](./KeyedDecodingContainer)
  - [KeyedEncodingContainer](./KeyedEncodingContainer)
  - [UIApplication](./UIApplication)
  - [UIImage](./UIImage)
