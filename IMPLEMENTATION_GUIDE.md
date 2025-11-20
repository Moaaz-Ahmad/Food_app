# Food Recipes Application - Implementation Guide

## Project Overview
This is a complete React Native food recipes application that allows users to browse recipes by category, view detailed recipe information, save favorites, and create custom recipes.

## Completed Implementation

### 1. HomeScreen Component ✓
**Location:** `src/screens/HomeScreen.js`

**Implementation Details:**
- Renders Categories component with props: `categories`, `activeCategory`, `handleChangeCategory`
- Renders Recipes (FoodItems) component with props: `foods`, `categories`
- Filters recipes based on selected category
- Displays greeting header with avatar
- Contains hardcoded recipe data for multiple categories (Beef, Chicken, Dessert, etc.)

**Key Features:**
- Category filtering
- Recipe data management
- Responsive layout with scroll support

---

### 2. Recipes Component ✓
**Location:** `src/components/recipes.js`

**Implementation Details:**
- Uses FlatList to display recipes in a 2-column grid
- Implements ArticleCard for individual recipe items
- Navigates to RecipeDetailScreen on recipe click
- Responsive image heights based on index

**Key Code:**
```javascript
<FlatList
  data={foods}
  numColumns={2}
  keyExtractor={(item) => item.idFood}
  renderItem={renderItem}
  columnWrapperStyle={styles.row}
/>
```

---

### 3. RecipeDetailScreen Component ✓
**Location:** `src/screens/RecipeDetailScreen.js`

**Implementation Details:**
- Displays recipe image, title, and category
- Shows cooking information (time, servings, calories, origin)
- Lists ingredients with measurements
- Displays cooking instructions
- Implements favorite toggle functionality using Redux

**Sections:**
1. Recipe Image
2. Back and Favorite buttons
3. Recipe Title & Category
4. Cooking Info (⏰ 35 mins, 👥 4 servings, 🔥 420 cal, ⭐ Origin)
5. Ingredients List with bullet points
6. Instructions

---

### 4. Redux favoritesSlice ✓
**Location:** `src/redux/favoritesSlice.js`

**Implementation Details:**
```javascript
toggleFavorite: (state, action) => {
  const recipe = action.payload;
  const existingIndex = state.favoriterecipes.findIndex(
    (item) => item.idFood === recipe.idFood
  );
  
  if (existingIndex >= 0) {
    // Recipe exists, remove it
    state.favoriterecipes.splice(existingIndex, 1);
  } else {
    // Recipe doesn't exist, add it
    state.favoriterecipes.push(recipe);
  }
}
```

**Features:**
- Add/remove recipes from favorites
- Persists favorite state across the app
- Uses Redux Toolkit's createSlice

---

### 5. FavoriteScreen Component ✓
**Location:** `src/screens/FavoriteScreen.js`

**Implementation Details:**
- Displays list of favorite recipes using FlatList
- Shows empty state when no favorites exist
- Navigates to RecipeDetailScreen on recipe click
- Implements back button navigation

**Key Features:**
- FlatList with responsive cards
- Recipe images with dynamic heights
- Truncated recipe names (20 characters max)
- Go back button for navigation

---

### 6. RecipesFormScreen Component ✓
**Location:** `src/screens/RecipesFormScreen.js`

**Implementation Details:**
```javascript
const saverecipe = async () => {
  const newrecipe = { title, image, description };
  const existingRecipes = await AsyncStorage.getItem("customrecipes");
  let recipes = existingRecipes ? JSON.parse(existingRecipes) : [];
  
  if (recipeToEdit) {
    recipes[recipeIndex] = newrecipe;
  } else {
    recipes.push(newrecipe);
  }
  
  await AsyncStorage.setItem("customrecipes", JSON.stringify(recipes));
  navigation.goBack();
};
```

**Form Fields:**
- Title input
- Image URL input with preview
- Description textarea
- Save button

---

### 7. CustomRecipesScreen Component ✓
**Location:** `src/screens/CustomRecipesScreen.js`

**Implementation Details:**
- Displays custom recipe details
- Shows recipe image, title, and description
- Implements favorite toggle for custom recipes
- Back button navigation

**Features:**
- Recipe image display
- Content section with description
- Favorite button (♥/♡)
- Back button

---

### 8. MyRecipeScreen Component ✓
**Location:** `src/screens/MyRecipeScreen.js`

**Implementation Details:**

**CRUD Operations:**
1. **Create**: Navigate to RecipesFormScreen
2. **Read**: Fetch recipes from AsyncStorage
3. **Update**: Edit recipe and save changes
4. **Delete**: Remove recipe from storage

**Key Functions:**
```javascript
// Fetch recipes
const fetchrecipes = async () => {
  const storedRecipes = await AsyncStorage.getItem("customrecipes");
  if (storedRecipes) {
    setrecipes(JSON.parse(storedRecipes));
  }
};

// Add new recipe
const handleAddrecipe = () => {
  navigation.navigate("RecipesFormScreen");
};

// View recipe
const handlerecipeClick = (recipe) => {
  navigation.navigate("CustomRecipesScreen", { recipe });
};

// Delete recipe
const deleterecipe = async (index) => {
  const updatedrecipes = [...recipes];
  updatedrecipes.splice(index, 1);
  await AsyncStorage.setItem("customrecipes", JSON.stringify(updatedrecipes));
  setrecipes(updatedrecipes);
};

// Edit recipe
const editrecipe = (recipe, index) => {
  navigation.navigate("RecipesFormScreen", {
    recipeToEdit: recipe,
    recipeIndex: index,
  });
};
```

**UI Features:**
- Recipe cards with images
- Truncated descriptions (50 characters)
- Edit and Delete buttons
- Add New Recipe button
- Loading state with ActivityIndicator

---

## Navigation Structure

The app uses React Navigation with the following screens:
1. **WelcomeScreen** - Initial splash screen
2. **HomeScreen** - Main recipe browsing
3. **RecipeDetailScreen** - Detailed recipe view
4. **MyRecipeScreen** - Custom recipes management
5. **FavoriteScreen** - Favorite recipes list
6. **RecipesFormScreen** - Add/Edit recipe form
7. **CustomRecipesScreen** - Custom recipe details

---

## Data Management

### AsyncStorage
Used for persisting custom recipes:
- Key: `"customrecipes"`
- Format: JSON array of recipe objects

### Redux Store
Manages favorite recipes state:
- State: `favorites.favoriterecipes`
- Action: `toggleFavorite`

---

## Recipe Data Structure

```javascript
{
  idFood: "unique_id",
  idCategory: "category_id",
  category: "Beef",
  recipeName: "Beef Stroganoff",
  recipeInstructions: "Cooking steps...",
  recipeImage: "https://...",
  recipeCategory: "Beef",
  recipeOrigin: "Russian",
  cookingDescription: "Brief description...",
  recipeTags: "Creamy,Meat",
  ingredients: [
    {
      ingredientName: "Beef Sirloin",
      measure: "500g"
    }
  ]
}
```

---

## Running the Application

### Installation
```bash
cd FoodRecipe
npm install --force
```

### Run on Web
```bash
npm run web
```

The app will be available at: http://localhost:8081

### Run on Mobile
- Scan QR code with Expo Go app
- Or press 'a' for Android emulator
- Or press 'i' for iOS simulator

---

## Features Implemented

✓ Browse recipes by category
✓ View detailed recipe information
✓ Toggle favorite recipes
✓ View favorite recipes list
✓ Create custom recipes
✓ Edit custom recipes
✓ Delete custom recipes
✓ View custom recipe details
✓ Persistent storage (AsyncStorage)
✓ State management (Redux)
✓ Responsive design
✓ Navigation between screens
✓ Image display from URLs
✓ Form validation
✓ Loading states
✓ Empty states

---

## Technologies Used

- **React Native** - Mobile framework
- **Expo** - Development platform
- **Redux Toolkit** - State management
- **React Navigation** - Navigation
- **AsyncStorage** - Local storage
- **React Native Responsive Screen** - Responsive design
- **React Native Reanimated** - Animations

---

## Testing

The application has been tested and verified with:
- All screens rendering correctly
- Navigation working between all screens
- CRUD operations functioning properly
- Favorites system working
- Custom recipes creation and management
- AsyncStorage persistence
- Redux state updates

---

## Optional: GitHub Repository

To save your progress:

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit changes
git commit -m "Complete Food Recipes Application implementation"

# Add remote repository
git remote add origin <your-github-repo-url>

# Push to GitHub
git push -u origin main
```

---

## Optional: Expo Snack Testing

1. Visit https://snack.expo.dev/
2. Click the three dots → "Import git repository"
3. Paste your GitHub repository URL
4. Click "Import repository"
5. Test on Web, Android, iOS, or scan QR code with Expo Go

---

## Troubleshooting

### Package Version Warnings
The app may show warnings about package versions. These are generally safe to ignore, but if you encounter issues:

```bash
npx expo install --fix
```

### Clear Cache
If you experience bundling issues:

```bash
npx expo start -c
```

---

## Project Structure

```
FoodRecipe/
├── src/
│   ├── components/
│   │   ├── categories.js
│   │   └── recipes.js
│   ├── navigation/
│   │   └── index.js
│   ├── redux/
│   │   ├── favoritesSlice.js
│   │   └── store.js
│   └── screens/
│       ├── WelcomeScreen.js
│       ├── HomeScreen.js
│       ├── RecipeDetailScreen.js
│       ├── MyRecipeScreen.js
│       ├── FavoriteScreen.js
│       ├── RecipesFormScreen.js
│       └── CustomRecipesScreen.js
├── assets/
├── App.js
├── package.json
└── README.md
```

---

## Summary

This Food Recipes Application is a fully functional React Native app that demonstrates:
- Component-based architecture
- State management with Redux
- Local data persistence
- Navigation between screens
- CRUD operations
- Responsive UI design
- Data fetching and display
- Form handling
- User interaction patterns

All requirements from the lab have been successfully implemented and tested.
