# University Names Search App

## Overview

This project is a simple web application that allows users to search for universities by entering a country name (or search keyword). The application fetches university data from the free Hipolabs Universities API and displays matching university names in a list.

The project is built using:

- HTML5
- CSS3
- JavaScript (ES6)
- Axios (for API requests)

---

## Project Structure

```text
University-Names-main/
│
├── index.html      # User interface
├── style.css       # Styling
└── pra.js          # API calls and application logic
```

---

## Application Workflow

```text
User enters search text
            ↓
Clicks "Click me" button
            ↓
JavaScript calls Hipolabs API
            ↓
API returns matching universities
            ↓
show() creates list items
            ↓
Results displayed on screen
```

---

## File Explanation

### 1. index.html

This file creates the user interface.

Key elements:

```html
<input type="text">
<button id="btn">Click me</button>
<ul id="list"></ul>
```

#### Purpose

- Input field receives search text.
- Button starts the search.
- UL element displays results.

External libraries:

```html
<script src="https://cdn.jsdelivr.net/npm/axios@1.6.7/dist/axios.min.js"></script>
```

Axios is used to make HTTP requests.

---

### 2. style.css

Provides basic styling.

```css
#btn{
    font-size: 30px;
}
```

#### Styling Features

- Larger button text
- Larger input field text
- Center-aligned content
- Centered page heading

---

### 3. pra.js

Contains all application logic.

---

## API Endpoint

```javascript
let url = "http://universities.hipolabs.com/search?name=";
```

This API returns universities matching the search query.

Example:

```http
http://universities.hipolabs.com/search?name=pakistan
```

---

## Button Click Event

```javascript
btn.addEventListener("click", async ()=>{
    let uniname = document.querySelector("input").value;
    let col = await getapi(uniname);
    show(col);
});
```

### What Happens?

1. Reads user input.
2. Calls getapi().
3. Waits for API response.
4. Sends results to show().

---

## Fetching Data

```javascript
async function getapi(uniname)
```

Purpose:

- Sends GET request using Axios.
- Receives university data.
- Returns array of universities.

Code:

```javascript
let res = await axios.get(url + uniname);
return res.data;
```

Example Response:

```json
[
  {
    "name": "University of Karachi"
  },
  {
    "name": "Lahore University of Management Sciences"
  }
]
```

---

## Displaying Results

```javascript
function show(col)
```

Purpose:

- Clears previous results.
- Creates a new list item for each university.
- Appends items to the UL element.

Important code:

```javascript
list.innerText = "";
```

Clears old search results.

```javascript
let ele = document.createElement("li");
ele.innerText = cols.name;
list.appendChild(ele);
```

Creates and displays university names.

---

## How to Run

### Method 1

1. Download project.
2. Extract ZIP file.
3. Open index.html in browser.

### Method 2 (Recommended)

1. Open project in VS Code.
2. Install Live Server extension.
3. Right-click index.html.
4. Select Open with Live Server.

---

## Example Usage

Search Input:

```text
Pakistan
```

Output:

```text
University of Karachi
Lahore University of Management Sciences
National University of Sciences and Technology
...
```

---

## Possible Improvements

### Search on Enter Key

```javascript
input.addEventListener("keypress", (e)=>{
    if(e.key === "Enter"){
        btn.click();
    }
});
```

### Show Country Name

Display:

```text
University Name
Country
```

### Add Loading Indicator

```javascript
Loading...
```

while waiting for API response.

### Better Error Handling

```javascript
catch(error){
    alert("Unable to fetch data");
}
```

### Improve UI

- Cards instead of list items
- Responsive design
- Dark mode
- Search suggestions

---

## Technologies Used

- HTML5
- CSS3
- JavaScript ES6
- Axios
- Hipolabs Universities API

---

## Code Summary

### getapi()

Fetches university data from API.

### show()

Displays results on screen.

### Event Listener

Triggers search when user clicks the button.

---

## Author

Educational JavaScript project demonstrating:

- API Integration
- Async/Await
- Axios Requests
- DOM Manipulation
- Dynamic List Rendering
