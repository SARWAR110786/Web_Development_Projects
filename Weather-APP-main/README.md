# Weather App

## Overview
This is a simple Weather Application built with **HTML, CSS, and JavaScript**. It allows users to search for a city and fetch current weather information using the OpenWeatherMap API.

### Features
- Search weather by city name
- Displays current temperature in Celsius
- Displays weather condition (Clear, Clouds, Rain, etc.)
- Shows weather icon provided by OpenWeatherMap
- Handles invalid city searches with a "City Not Found" message
- Clean and responsive UI

---

## Project Structure

```text
Weather-APP-main/
│
├── index.html      # Main webpage structure
├── style.css       # Styling and layout
└── pra.js          # Weather API logic and DOM updates
```

---

## How It Works

### 1. HTML (index.html)

The HTML file provides:

- A search input field inside a form.
- A weather display container.
- Links to the stylesheet and JavaScript file.

Important elements:

```html
<input type="search" id="search" placeholder="Search by City Name">
<div class="row" id="weather"></div>
```

- `#search` receives the city name.
- `#weather` is dynamically updated with weather data.

---

### 2. CSS (style.css)

The CSS file:

- Centers content vertically and horizontally.
- Uses a blue background.
- Styles the search bar.
- Formats weather information.

Key styles:

```css
main{
    width:100%;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
}
```

---

### 3. JavaScript (pra.js)

#### API Key

```javascript
let API_KEY = "YOUR_API_KEY";
```

The application uses the OpenWeatherMap API.

---

### DOM Selection

```javascript
let weather = document.querySelector("#weather");
let search = document.querySelector("#search");
let form = document.querySelector("form");
```

These elements are used to:

- Read user input
- Listen for form submissions
- Update the UI

---

### Fetching Weather Data

```javascript
async function getapi(city)
```

This function:

1. Builds the API URL.
2. Sends a request using `fetch()`.
3. Converts the response into JSON.
4. Passes the result to `showweather()`.

API URL format:

```javascript
https://api.openweathermap.org/data/2.5/weather?q=CITY_NAME&appid=API_KEY&units=metric
```

---

### Displaying Weather

```javascript
const showweather = (dat) => {}
```

This function:

- Checks whether the city exists.
- Displays the weather icon.
- Displays temperature.
- Displays weather condition.

Example output:

```text
29°C
Clouds
```

---

### Form Submission

```javascript
form.addEventListener("submit", function(event){
    getapi(search.value);
    event.preventDefault();
});
```

When the user submits the form:

1. The city name is read.
2. Weather data is fetched.
3. The page does not reload.

---

## API Used

OpenWeatherMap Current Weather API

Example:

```http
https://api.openweathermap.org/data/2.5/weather?q=London&appid=API_KEY&units=metric
```

---

## Running the Project

### Option 1: Open Directly

1. Download the project.
2. Open `index.html` in a browser.

### Option 2: VS Code Live Server

1. Open the project in VS Code.
2. Install Live Server.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

---

## Suggested Improvements

### Security

Do not expose API keys in frontend code for production applications.

### Better Error Handling

```javascript
if (!res.ok) {
    throw new Error("Failed to fetch weather data");
}
```

### Additional Features

- Humidity display
- Wind speed
- Sunrise and sunset
- 5-day forecast
- Current location weather
- Dark/Light theme
- Loading spinner

---

## Example Workflow

1. User enters a city name.
2. Form submits.
3. JavaScript calls OpenWeatherMap API.
4. API returns weather data.
5. Weather information is displayed on the page.

```text
User Search
      ↓
Fetch API
      ↓
OpenWeatherMap
      ↓
JSON Response
      ↓
Update DOM
      ↓
Display Weather
```

---

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- Fetch API
- OpenWeatherMap API

---

## Author

Simple Weather App project demonstrating API integration using vanilla JavaScript.
