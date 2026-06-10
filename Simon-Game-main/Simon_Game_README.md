# Simon Says Game

## Overview

Simon Says Game is a browser-based memory game built with HTML, CSS, and JavaScript.

The game generates a sequence of colored button flashes. The player must remember and repeat the sequence correctly. Each successful round increases the level and adds a new color to the sequence.

---

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)

---

## Project Structure

```text
Simon-Game-main/
│
├── index.html        # Game interface
├── styleshet.css     # Game styling
└── logic.js          # Game logic
```

---

## Game Rules

1. Press any key to start the game.
2. A color button flashes.
3. Click the same color.
4. Every level adds another color to the sequence.
5. Repeat the entire sequence correctly.
6. Wrong input ends the game.
7. Your score is based on the highest level reached.

---

## Application Flow

```text
Press Any Key
       ↓
Game Starts
       ↓
Random Color Flashes
       ↓
User Clicks Colors
       ↓
Sequence Checked
       ↓
Correct → Next Level
Wrong → Game Over
```

---

## index.html

### Heading Section

```html
<h1>Simon Says Game</h1>
<h3>Press any key to start the game</h3>
<h4 id="score">High Score is</h4>
```

Displays:

- Game title
- Instructions
- High score area

---

### Button Grid

Contains four colored buttons:

```html
red
yellow
green
purple
```

Example:

```html
<div class="btn red" id="red"></div>
```

Each button acts as a game input.

---

## styleshet.css

### Button Styling

```css
.btn{
    height:150px;
    width:150px;
}
```

Creates large clickable game buttons.

---

### Color Classes

```css
.red
.yellow
.green
.purple
```

Assign unique colors to each button.

---

### Flash Effect

```css
.flash{
    background-color:white;
}
```

Used when the game shows the sequence.

---

### User Click Effect

```css
.userflash{
    background-color:black;
}
```

Shows feedback when user clicks.

---

## logic.js

Contains the complete game logic.

---

## Variables

### Game Sequence

```javascript
let gameSeq = [];
```

Stores the generated pattern.

Example:

```javascript
["green","red","yellow"]
```

---

### User Sequence

```javascript
let userSeq = [];
```

Stores player clicks.

---

### Level

```javascript
let level = 0;
```

Tracks current game level.

---

### High Score

```javascript
let highScore = 0;
```

Stores highest score.

---

## Starting the Game

```javascript
document.addEventListener("keypress", function(){
})
```

When any key is pressed:

```javascript
started = true;
levelUp();
```

The first level begins.

---

## btnFlash()

```javascript
function btnFlash(btn)
```

Purpose:

Highlights a randomly selected button.

Example:

```javascript
btn.classList.add("flash");
```

Then removes the effect after:

```javascript
250ms
```

---

## userFlash()

```javascript
function userFlash(btn)
```

Provides click feedback when the user presses a button.

---

## levelUp()

```javascript
function levelUp()
```

Responsibilities:

1. Increase level.
2. Reset user sequence.
3. Generate random color.
4. Add color to game sequence.
5. Flash generated button.

Example:

```javascript
let randIdx = Math.floor(Math.random()*4);
```

Selects one of four colors.

---

## checkAns()

```javascript
function checkAns(idx)
```

Compares:

```javascript
userSeq[idx]
```

with:

```javascript
gameSeq[idx]
```

### Correct Answer

```javascript
setTimeout(levelUp,1000);
```

Moves to the next level.

### Wrong Answer

Displays:

```text
Game Over
```

Changes background to red and resets the game.

---

## btnPress()

```javascript
function btnPress()
```

Triggered whenever a color button is clicked.

Responsibilities:

- Store clicked color
- Animate button
- Validate answer

Example:

```javascript
userSeq.push(user);
```

---

## reset()

```javascript
function reset()
```

Resets:

```javascript
started
level
gameSeq
userSeq
```

for a new game.

---

## high()

```javascript
function high()
```

Updates the score display.

---

## Issues Found

### 1. High Score Logic Bug

Current:

```javascript
highScore = level;
```

This overwrites the score every game.

Recommended:

```javascript
highScore = Math.max(highScore, level);
```

---

### 2. High Score Display Bug

Current:

```javascript
Your High Score is ${level}
```

Should use:

```javascript
Your High Score is ${highScore}
```

---

### 3. Multiple Key Presses

Current:

```javascript
document.addEventListener("keypress"...)
```

Even after the game starts, additional key presses call:

```javascript
levelUp();
```

Recommended:

```javascript
if(!started){
   started = true;
   levelUp();
}
```

Move `levelUp()` inside the condition.

---

### 4. CSS Filename Typo

Current:

```text
styleshet.css
```

Recommended:

```text
stylesheet.css
```

for readability.

---

### 5. Accessibility Improvement

Use buttons instead of clickable divs:

```html
<button class="btn red"></button>
```

---

## Suggested Enhancements

### Sound Effects

Play sounds for each color.

### Mobile Support

Use:

```javascript
touchstart
```

events.

### Local Storage

Save high scores:

```javascript
localStorage
```

### Difficulty Modes

Easy / Medium / Hard

### Restart Button

Allow restarting without refreshing.

---

## Learning Concepts

This project demonstrates:

- Arrays
- Event Handling
- DOM Manipulation
- Timers (setTimeout)
- Game State Management
- Random Number Generation
- Interactive UI Design

---

## Author

Simon Says Game project created for learning JavaScript game development and DOM-based user interactions.
