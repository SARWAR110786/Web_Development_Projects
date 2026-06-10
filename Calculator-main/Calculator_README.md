# Calculator App

## Overview

This project is a simple Calculator application built using HTML, CSS, and JavaScript.

The calculator provides a user interface with buttons for:

- Numbers (0–9)
- Double zero (00)
- Decimal point (.)
- Arithmetic operators (+, -, *, /)
- Percentage (%)
- Clear (AC)
- Delete (DEL)
- Equals (=)

The design resembles a modern calculator with a dark theme and gradient background.

---

## Project Structure

```text
Calculator-main/
│
├── index.html      # Calculator UI
├── style.css       # Calculator styling
└── java.js         # Calculator functionality
```

---

## Important Observation

The file:

```text
java.js
```

is currently empty.

This means the calculator interface is complete, but no calculation logic has been implemented yet.

Currently:

✅ UI exists

❌ Calculator operations do not work

---

## File Explanation

### 1. index.html

The HTML file creates the calculator layout.

Main container:

```html
<div class="cal">
``

Contains:

```html
<input type="text" id="inputBox">
```

Used as the calculator display.

---

### Calculator Buttons

#### First Row

```html
AC
DEL
%
/
```

Functions:

- AC → Clear all input
- DEL → Remove last character
- % → Percentage
- / → Division

---

#### Second Row

```html
7 8 9 *
```

Multiplication operator.

---

#### Third Row

```html
4 5 6 -
```

Subtraction operator.

---

#### Fourth Row

```html
1 2 3 +
```

Addition operator.

---

#### Fifth Row

```html
00 0 . =
```

Equals button performs calculation.

---

## CSS Explanation

### Global Reset

```css
*{
    margin:0;
    padding:0;
}
```

Removes default browser spacing.

---

### Body Styling

```css
body{
    display:flex;
    justify-content:center;
    align-items:center;
}
```

Purpose:

- Center calculator horizontally
- Center calculator vertically

---

### Background

```css
background: linear-gradient(45deg,#0a0a0a,#3a4452);
```

Creates a dark modern gradient.

---

### Calculator Box

```css
.cal{
    border-radius:20px;
    box-shadow:2px 4px 2px 3px rgb(59,59,59);
}
```

Adds:

- Rounded corners
- Shadow effect

---

### Input Display

```css
input{
    width:320px;
    font-size:40px;
    text-align:right;
}
```

Features:

- Large text
- Right aligned like real calculators
- Transparent background

---

### Buttons

```css
button{
    width:60px;
    height:60px;
    border-radius:50%;
}
```

Creates circular calculator buttons.

---

### Operator Buttons

```css
.operator{
    color: rgb(255,189,67);
}
```

Highlights operators in orange.

---

### Equal Button

```css
.equalBtn{
    background-color: rgb(230,162,37);
}
```

Makes the equals button stand out.

---

## Missing JavaScript Logic

The calculator requires JavaScript to:

### Number Input

```javascript
display.value += button.innerText;
```

Add clicked number to display.

---

### Clear Function

```javascript
display.value = "";
```

AC button clears display.

---

### Delete Function

```javascript
display.value =
display.value.slice(0,-1);
```

DEL removes last character.

---

### Calculation

```javascript
display.value =
eval(display.value);
```

Evaluates expression.

Example:

```text
5 + 5
```

Result:

```text
10
```

---

## Suggested Complete java.js

```javascript
let input = document.getElementById("inputBox");
let buttons = document.querySelectorAll("button");

let string = "";

buttons.forEach(button => {
    button.addEventListener("click", (e) => {

        let value = e.target.innerHTML;

        if(value == "="){
            string = eval(string);
            input.value = string;
        }
        else if(value == "Ac"){
            string = "";
            input.value = string;
        }
        else if(value == "DEL"){
            string = string.slice(0,-1);
            input.value = string;
        }
        else{
            string += value;
            input.value = string;
        }

    });
});
```

---

## Application Flow

```text
User clicks button
        ↓
JavaScript captures click
        ↓
Value added to display
        ↓
User presses =
        ↓
Expression evaluated
        ↓
Result displayed
```

---

## Features That Can Be Added

### Keyboard Support

Allow:

```text
0-9
+ - * /
Enter
Backspace
```

---

### Scientific Calculator

Add:

```text
sin()
cos()
tan()
sqrt()
pow()
```

---

### History Panel

Store previous calculations.

---

### Theme Switcher

Dark Mode / Light Mode

---

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)

---

## Learning Concepts

This project helps practice:

- DOM Manipulation
- Event Listeners
- Calculator Logic
- CSS Layout Design
- User Interface Design
- JavaScript Expressions

---

## Author

Frontend Calculator Project built for learning JavaScript fundamentals and DOM interactions.
