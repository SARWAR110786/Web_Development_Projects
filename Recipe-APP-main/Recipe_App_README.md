# Recipe App

## Overview

Recipe App is a web application that allows users to search for recipes and view detailed cooking instructions using data from TheMealDB API.

The application fetches recipes dynamically and displays:

- Recipe image
- Meal name
- Country/Area
- Category
- Ingredients list
- Cooking instructions

The project is built using:

- HTML5
- CSS3
- JavaScript (ES6)
- Axios
- TheMealDB API

---

## Features

- Search recipes by meal name
- Fetch recipe data from an external API
- Display recipe cards dynamically
- View ingredients and measurements
- Display cooking instructions in a popup
- Responsive design for mobile devices

---

## Project Structure

```text
Recipe-APP-main/
│
├── index.html      # User interface
├── style.css       # Application styling
└── script.js       # Recipe search logic
```

---

## Application Workflow

```text
User enters recipe name
          ↓
Clicks Search
          ↓
Axios API request sent
          ↓
TheMealDB returns recipes
          ↓
Recipe cards generated
          ↓
User clicks "Review Recipe"
          ↓
Recipe popup opens
          ↓
Ingredients + Instructions shown
```

---

## index.html

### Header

Contains:

```html
<h1>Recipe APP</h1>
```

and a search form:

```html
<input type="text" class="searchBox">
<button class="search">Search</button>
```

Used to search recipes.

---

### Recipe Container

```html
<div class="recipe-container">
```

This section dynamically displays recipe cards returned from the API.

---

### Recipe Popup

```html
<div class="recipe-popup">
```

Used to display:

- Recipe name
- Ingredients
- Cooking instructions

without leaving the page.

---

## JavaScript (script.js)

### DOM Selection

```javascript
let searchbtn = document.querySelector(".search");
let recipeContainer = document.querySelector(".recipe-container");
let searchbox = document.querySelector(".searchBox");
```

Used to access UI elements.

---

### fetchdata()

```javascript
let fetchdata = async(query) => {}
```

Responsibilities:

1. Show loading message.
2. Send API request.
3. Receive recipe data.
4. Generate recipe cards.

API Endpoint:

```javascript
https://www.themealdb.com/api/json/v1/1/search.php?s=${query}
```

Example:

```http
https://www.themealdb.com/api/json/v1/1/search.php?s=chicken
```

---

### Dynamic Recipe Card

Each recipe card displays:

```javascript
meal.strMeal
meal.strMealThumb
meal.strArea
meal.strCategory
```

Example:

```html
<img src="recipe.jpg">
<h3>Chicken Curry</h3>
<p>Indian Dish</p>
```

---

### Review Recipe Button

```javascript
button.addEventListener("click", () => {
    openPopup(meal);
});
```

Opens detailed recipe information.

---

### openPopup()

```javascript
let openPopup = (meal) => {}
```

Displays:

- Recipe title
- Ingredients list
- Instructions

Inside the popup window.

---

### fetchIngredents()

```javascript
let fetchIngredents = (meal) => {}
```

Loops through:

```javascript
strIngredient1
strIngredient2
...
strIngredient20
```

and creates a complete ingredients list.

Example:

```html
<li>1 tsp Salt</li>
<li>500g Chicken</li>
```

---

### Close Popup

```javascript
recipeCloseBtn.addEventListener("click", () => {
    recipeDetailsContent.parentElement.style.display = "none";
});
```

Closes the recipe details popup.

---

## CSS Explanation

### Layout

Uses:

```css
display: flex;
display: grid;
```

for alignment and responsive layout.

---

### Recipe Grid

```css
.recipe-container{
    display:grid;
    grid-template-columns:
    repeat(auto-fit,minmax(300px,1fr));
}
```

Creates responsive recipe cards.

---

### Recipe Card

Features:

- White background
- Hover animation
- Shadow effect
- Rounded corners

```css
.recipe:hover{
    transform: scale(1.02);
}
```

---

### Popup Window

```css
.recipe-popup{
    position:fixed;
}
```

Displays recipe details in a centered modal.

---

### Responsive Design

```css
@media screen and (max-width:600px)
```

Adjusts layout for mobile devices.

---

## Issues Found

### 1. Spelling Mistakes

Current:

```javascript
fetchIngredents()
IngredentsList
```

Recommended:

```javascript
fetchIngredients()
ingredientsList
```

---

### 2. Incorrect CSS Property

Current:

```css
font-family: 18px;
```

Appears in:

```css
form input[type="text"], button[type="search"]
.recipe-close-btn
```

Should be:

```css
font-size: 18px;
```

---

### 3. Hover Selector Bug

Current:

```css
form button[type="submit"]:hover
```

Button type is:

```html
type="search"
```

Recommended:

```css
form button[type="search"]:hover
```

---

### 4. Missing No-Result Handling

Current code assumes:

```javascript
res.data.meals.forEach(...)
```

If API returns:

```javascript
meals = null
```

the app will throw an error.

Recommended:

```javascript
if(!res.data.meals){
   recipeContainer.innerHTML =
   "<h2>No recipes found</h2>";
   return;
}
```

---

### 5. Popup Display Logic

Current:

```javascript
recipeDetailsContent.parentElement.style.display = "block";
```

Using the popup element directly would improve readability.

---

## Suggested Enhancements

### Add Recipe Videos

Display:

```javascript
meal.strYoutube
```

with embedded YouTube videos.

### Add Recipe Tags

Show:

```javascript
meal.strTags
```

### Favorite Recipes

Store favorites using:

```javascript
localStorage
```

### Loading Spinner

Replace:

```html
Fetching Recipes...
```

with a loading animation.

### Search on Enter

Automatically search when Enter is pressed.

---

## Technologies Used

- HTML5
- CSS3
- JavaScript ES6
- Axios
- TheMealDB API

---

## Learning Concepts

This project demonstrates:

- API Integration
- Async/Await
- Axios Requests
- Dynamic DOM Manipulation
- Event Handling
- Responsive Design
- Modal Popups

---

## Author

Recipe App project created for learning API integration, JavaScript DOM manipulation, and responsive frontend development.
