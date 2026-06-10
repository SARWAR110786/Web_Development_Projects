# CV Maker (Resume Generator)

## Overview

CV Maker is a simple Resume Generator web application built with:

- HTML5
- CSS3
- JavaScript
- Bootstrap 5

The application allows users to enter personal and professional information, upload a profile picture, and automatically generate a printable resume/CV template.

---

## Features

### Personal Information
- Full Name
- Designation
- Address
- Phone Number
- Email Address
- Multiple Languages
- Profile Picture Upload

### Professional Information
- Career Objective
- Multiple Qualifications
- Multiple Work Experiences

### Resume Generation
- Automatically fills a CV template
- Displays uploaded profile image
- Generates qualification and experience lists dynamically
- Printable resume layout

---

## Project Structure

```text
CV-Maker-main/
│
├── index.html      # User interface and CV template
├── style.css       # Styling
└── js.js           # Resume generation logic
```

---

## How the Application Works

```text
User enters information
            ↓
User clicks Generate CV
            ↓
JavaScript reads form values
            ↓
Template is populated
            ↓
Profile image is loaded
            ↓
Generated CV displayed
            ↓
User can print CV
```

---

## index.html

This file contains two major sections:

### 1. CV Form

Collects user information.

Fields include:

```html
Name
Designation
Address
Phone Number
Email
Languages
Objective
Qualifications
Work Experience
Profile Picture
```

Bootstrap classes are used for layout:

```html
container
row
col-md-6
form-control
btn
```

---

### Dynamic Input Sections

#### Languages

```javascript
changLang()
```

Adds new language input fields.

#### Qualifications

```javascript
adqu()
```

Adds qualification textareas.

#### Work Experience

```javascript
addwe()
```

Adds experience textareas.

---

## style.css

Provides visual styling.

### Important Classes

#### CV Hidden State

```css
.cv-t{
    display:none;
}
```

Used to hide CV template initially.

---

#### Form Hidden State

```css
.com{
    display:none;
}
```

Hides input form after CV generation.

---

#### Profile Image

```css
.imag{
    width:200px;
    border-radius:50%;
}
```

Displays image in circular shape.

---

#### CV Container

```css
.cv-template{
    width:60%;
    border:2px solid black;
}
```

Defines printable resume area.

---

## JavaScript (js.js)

This file contains all application logic.

---

## addwe()

```javascript
function addwe()
```

Purpose:

Creates additional work experience textareas dynamically.

Example:

```javascript
let node = document.createElement("textarea");
```

Appends new fields to:

```html
#chil
```

---

## changLang()

```javascript
function changLang()
```

Purpose:

Creates additional language input fields.

Example:

```javascript
let node = document.createElement("input");
```

---

## adqu()

```javascript
function adqu()
```

Purpose:

Adds additional qualification textareas.

Appends fields into:

```html
#adqui
```

---

## generateCV()

Main function of the application.

### Step 1

Shows CV template:

```javascript
cvt.classList.remove("cv-t");
```

### Step 2

Hides input form:

```javascript
inp.classList.add("com");
```

### Step 3

Reads user input:

```javascript
document.getElementById("fname").value
```

### Step 4

Copies values into CV template:

```javascript
tnam.innerText = nam;
```

### Step 5

Loads uploaded image using:

```javascript
FileReader()
```

Example:

```javascript
reader.readAsDataURL(img);
```

### Step 6

Generates dynamic lists

Languages:

```javascript
<li>English</li>
<li>Urdu</li>
```

Qualifications:

```javascript
<li>Bachelor of Science</li>
```

Work Experience:

```javascript
<li>Frontend Developer</li>
```

---

## Profile Image Handling

The application uses:

```javascript
FileReader
```

Workflow:

```text
User uploads image
       ↓
FileReader reads file
       ↓
Converts to Base64 URL
       ↓
Sets image src
       ↓
Displays picture in CV
```

---

## Current Issues Found

### 1. Duplicate Function

```javascript
function cvPrint()
```

Exists twice.

The second function overwrites the first one.

Current code:

```javascript
function cvPrint() {

}
```

Fix:

```javascript
function cvPrint(){
    window.print();
}
```

---

### 2. Work Experience Bug

Current code:

```javascript
for(let wex of wexs){
    stn += `<li>${wex.value}</li>`
}
```

It appends data into `stn` instead of `st`.

Recommended:

```javascript
for(let wex of wexs){
    st += `<li>${wex.value}</li>`
}

document.getElementById("wee").innerHTML = st;
```

---

### 3. Unused Variable

```javascript
let change = document.getElementById("wex")
```

Not used anywhere.

Can be removed.

---

## Suggested Improvements

### Export as PDF

Use:

```javascript
window.print();
```

or PDF libraries such as:

- jsPDF
- html2pdf.js

---

### Form Validation

Validate:

- Email
- Phone Number
- Empty Fields

---

### Modern Resume Templates

Provide:

- Professional Template
- Creative Template
- Minimal Template

---

### Local Storage

Save entered information:

```javascript
localStorage.setItem()
```

---

### Dark Mode

Allow switching themes.

---

## Technologies Used

- HTML5
- CSS3
- JavaScript ES6
- Bootstrap 5
- FileReader API

---

## Learning Concepts

This project demonstrates:

- DOM Manipulation
- Dynamic Form Creation
- Bootstrap Layouts
- File Upload Handling
- FileReader API
- Dynamic HTML Generation
- Resume Template Creation

---

## Author

Resume Generator project built for learning JavaScript, DOM manipulation, and dynamic document generation.
