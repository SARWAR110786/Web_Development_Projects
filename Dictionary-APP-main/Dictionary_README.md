# Dictionary App

## Overview

Dictionary App is a simple web application that allows users to search for English words and retrieve their meanings, examples, and parts of speech using the free Dictionary API.

The project is built with:

- HTML5
- CSS3
- JavaScript (ES6)
- Axios
- DictionaryAPI.dev

---

## Features

- Search any English word
- Fetch real-time dictionary data
- Display word meaning
- Display part of speech
- Display usage examples
- Error handling for invalid words
- Clean and responsive UI

---

## Project Structure

```text
Dictionary-APP-main/
│
├── index.html      # Application UI
├── style.css       # Styling
└── script.js       # Dictionary logic
```

---

## How It Works

```text
User enters a word
          ↓
Clicks Search
          ↓
JavaScript sends API request
          ↓
Dictionary API returns data
          ↓
Word details extracted
          ↓
Results displayed on screen
```

---

## index.html

Creates the user interface.

### Header

```html
<header>
    <nav>
        <h1>Dictionary APP</h1>
    </nav>
</header>
```

Displays the application title.

---

### Search Form

```html
<form>
    <input type="text" placeholder="Enter Your Word">
    <button type="submit">Search</button>
</form>
```

Allows users to search for words.

---

### Result Container

```html
<div class="result"></div>
```

Used to dynamically display API results.

---

### Axios Library

```html
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
```

Provides HTTP request functionality.

---

## style.css

Controls the application's appearance.

### Body

```css
body{
    background-color: rgb(243,236,236);
}
```

Creates a light background.

---

### Header & Footer

```css
background-color: rgb(1,170,170);
```

Provides a teal theme.

---

### Search Form

```css
main form{
    display:flex;
    justify-content:center;
}
```

Places input and button side-by-side.

---

### Search Button

```css
cursor:pointer;
```

Adds click interaction.

---

## script.js

Contains the main application logic.

---

## DOM Selection

```javascript
let form = document.querySelector("form");
let result = document.querySelector(".result");
```

Used to:

- Capture form submissions
- Display results

---

## Form Submit Event

```javascript
form.addEventListener("submit",(e)=>{
    e.preventDefault();
});
```

Purpose:

- Prevent page refresh
- Start dictionary search

---

## Search Function

```javascript
const getwordinfo = async(word)=>{}
```

Responsibilities:

1. Show loading message.
2. Send API request.
3. Receive response.
4. Display data.

---

## API Request

```javascript
axios.get(
`https://api.dictionaryapi.dev/api/v2/entries/en/${word}`
)
```

Example:

```http
https://api.dictionaryapi.dev/api/v2/entries/en/hello
```

---

## Displaying Results

The application extracts:

```javascript
res.data[0].word
```

Word name.

```javascript
res.data[0].meanings[0].partOfSpeech
```

Part of speech.

```javascript
res.data[0].meanings[0].definitions[0].definition
```

Meaning.

```javascript
res.data[0].meanings[0].definitions[1].definition
```

Example usage.

---

## Example Output

```text
Word: Hello

Part Of Speech:
interjection

Meaning:
Used as a greeting.

Example:
Hello, how are you?
```

---

## Error Handling

Current code uses:

```javascript
try{
}
catch(error){
}
```

When a word is not found, an error message is shown.

---

## Issues Found

### Typo

Current code:

```javascript
"Not Fount"
```

Should be:

```javascript
"Not Found"
```

---

### Possible Undefined Example

Current code accesses:

```javascript
definitions[1]
```

Some words only contain one definition.

Safer version:

```javascript
definitions[1]?.definition || "No Example Available"
```

---

### Script Order Improvement

Currently:

```html
<script src="script.js"></script>
<script src="axios"></script>
```

Recommended:

```html
<script src="axios"></script>
<script src="script.js"></script>
```

Load Axios before using it.

---

## Running the Project

### Option 1

Open:

```text
index.html
```

directly in a browser.

### Option 2

Use VS Code Live Server.

1. Open project.
2. Install Live Server.
3. Run index.html.

---

## Suggested Enhancements

### Pronunciation Audio

Play word pronunciation.

### Synonyms

Display related words.

### Antonyms

Display opposite words.

### Search History

Store previous searches.

### Dark Mode

Allow theme switching.

### Enter Key Support

Search automatically when pressing Enter.

---

## Technologies Used

- HTML5
- CSS3
- JavaScript ES6
- Axios
- DictionaryAPI.dev

---

## Learning Concepts

This project demonstrates:

- API Integration
- Async/Await
- Axios Requests
- Error Handling
- DOM Manipulation
- Dynamic HTML Rendering

---

## Author

Dictionary App project created to practice JavaScript API integration and dynamic content rendering.
