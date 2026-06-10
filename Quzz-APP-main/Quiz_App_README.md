# Quiz App

## Overview

Quiz App is a simple multiple-choice quiz application built using HTML, CSS, and JavaScript.

The application presents questions one by one, allows users to select an answer, calculates the score, and displays the final result when the quiz is completed.

---

## Features

- Multiple-choice questions
- Radio button answer selection
- Automatic question navigation
- Score calculation
- Final result screen
- Clean and responsive interface

---

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)

---

## Project Structure

```text
Quzz-APP-main/
│
├── index.html      # Quiz interface
├── style.css       # Styling
└── js.js           # Quiz logic
```

---

## Application Flow

```text
Page Loads
     ↓
First Question Appears
     ↓
User Selects Answer
     ↓
Clicks Submit
     ↓
Next Question Loads
     ↓
Score Calculated
     ↓
Quiz Ends
     ↓
Final Result Displayed
```

---

## index.html

### Main Container

```html
<div class="main">
```

Centers the quiz card on the page.

---

### Quiz Box

```html
<div id="box">
```

Contains:

- Question
- Answer options
- Submit button

---

### Question Section

```html
<h3 id="quee"></h3>
```

Used to display the current question dynamically.

---

### Answer Options

```html
<input class="option" type="radio">
```

Four radio buttons represent:

```text
Option A
Option B
Option C
Option D
```

All options share:

```html
name="option"
```

which ensures only one answer can be selected.

---

### Submit Button

```html
<button onclick="submitQuiz()">
```

Calls:

```javascript
submitQuiz()
```

when clicked.

---

## style.css

Provides the visual design.

### Body

```css
background-color: rgb(37, 37, 151);
```

Creates a blue background.

---

### Main Layout

```css
display:flex;
justify-content:center;
align-items:center;
```

Centers content vertically and horizontally.

---

### Quiz Card

```css
#box
```

Features:

- White background
- Rounded corners
- Shadow effect

---

### Submit Button

```css
.btn
```

Styled with:

- Full width
- Rounded corners
- Shadow effect
- Pointer cursor

---

## JavaScript (js.js)

This file contains all quiz functionality.

---

## Question Data

Questions are stored inside:

```javascript
let ques = []
```

Example:

```javascript
{
  que:"What does HTML stand for?",
  a:"Hyper Text Markup Language",
  b:"High Tech Markup Language",
  c:"Home Tool Markup Language",
  d:"Hyperlinks and Text Markup Language",
  correct:"a"
}
```

Each question contains:

- Question text
- Four options
- Correct answer

---

## Variables

```javascript
let idx = 0;
```

Tracks current question index.

```javascript
let total = ques.length;
```

Stores total questions.

```javascript
let right = 0;
let wrong = 0;
```

Stores score.

---

## direct()

```javascript
function direct()
```

Purpose:

- Loads current question.
- Updates option labels.
- Checks if quiz has ended.

Important logic:

```javascript
if(idx === total){
    return endQuizz();
}
```

---

## submitQuiz()

```javascript
let submitQuiz = ()=>{}
```

Responsibilities:

1. Get selected answer.
2. Compare with correct answer.
3. Update score.
4. Move to next question.
5. Load next question.

---

## ansCheck()

```javascript
let ansCheck = ()=>{}
```

Purpose:

Returns selected answer.

Example return:

```javascript
"a"
```

or

```javascript
"b"
```

depending on selected option.

---

## reset()

```javascript
let reset = ()=>{}
```

Purpose:

Unchecks all radio buttons before loading the next question.

Example:

```javascript
input.checked = false;
```

---

## endQuizz()

```javascript
let endQuizz = ()=>{}
```

Displays final result.

Example output:

```text
Thankyou for playing the quiz

THE END

3 / 4 is your Score
```

Uses:

```javascript
innerHTML
```

to replace the quiz box content.

---

## Issues Found

### 1. User Can Submit Without Selecting Answer

Current:

```javascript
let ans = ansCheck();
```

If no option is selected:

```javascript
ans === undefined
```

and the answer is counted as wrong.

Recommended:

```javascript
if(!ans){
    alert("Please select an answer");
    return;
}
```

---

### 2. Typographical Errors

Current:

```text
Thankyou for palying the quizz
```

Recommended:

```text
Thank you for playing the quiz
```

---

### 3. Wrong Counter Not Displayed

Variable exists:

```javascript
wrong
```

but isn't shown in final result.

Add:

```javascript
Wrong Answers: ${wrong}
```

---

### 4. Inline Event Handler

Current:

```html
onclick="submitQuiz()"
```

Recommended:

```javascript
button.addEventListener("click", submitQuiz);
```

---

### 5. Hardcoded Questions

Questions are written directly in JavaScript.

Possible improvement:

- JSON file
- Database
- API

---

## Suggested Enhancements

### Timer

Add countdown timer:

```text
30 Seconds Per Question
```

---

### Progress Bar

Example:

```text
Question 2 of 10
```

---

### Random Questions

Shuffle questions each attempt.

---

### High Score System

Store scores using:

```javascript
localStorage
```

---

### Restart Quiz

Add:

```html
Restart Quiz
```

button after completion.

---

## Learning Concepts

This project demonstrates:

- Arrays of Objects
- DOM Manipulation
- Event Handling
- Radio Inputs
- Score Calculation
- Dynamic Content Rendering

---

## Author

Quiz App project created for learning JavaScript fundamentals and DOM-based application development.
