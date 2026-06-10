# Tic Tac Toe Game

## Overview

This project is a browser-based Tic Tac Toe game built using HTML, CSS, and JavaScript.

Two players take turns placing:

- O
- X

on a 3×3 board. The game automatically checks winning combinations and announces the winner when a player completes a valid pattern.

---

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)

---

## Project Structure

```text
Tik-tic-to-Game-main/
│
├── index.html      # Game UI
├── style.css       # Styling
└── js.js           # Game logic
```

---

## Features

- Two-player gameplay
- Automatic turn switching
- Winner detection
- Board reset functionality
- Disabled cells after selection
- Visual winner notification

---

## Application Flow

```text
Game Starts
      ↓
Player O Clicks
      ↓
Player X Clicks
      ↓
Winner Check Runs
      ↓
Winner Found?
   ↙         ↘
 Yes         No
  ↓           ↓
Show Result  Continue Game
```

---

## index.html

### Result Section

```html
<div class="container2">
    <p>Result</p>
</div>
```

Used to display the winner message.

---

### Game Board

```html
<div class="game">
```

Contains 9 buttons:

```html
<button class="box">1</button>
...
<button class="box">9</button>
```

Each button represents a Tic Tac Toe cell.

---

### Reset Button

```html
<button id="reset">
    Reset Button
</button>
```

Used to restart the game.

---

## style.css

### Body

```css
body{
    background-color: rgb(9,105,85);
}
```

Provides the green background.

---

### Game Grid

```css
.game{
    display:flex;
    flex-wrap:wrap;
}
```

Creates a 3×3 grid layout.

---

### Game Cells

```css
.box{
    height:18vmin;
    width:18vmin;
}
```

Features:

- Rounded corners
- Large text
- Clickable buttons

---

### Winner Effect

```css
.bodes{
    background-color:red;
}
```

Applied when a winner is found.

---

## JavaScript (js.js)

Contains all game logic.

---

## Variables

### Game Cells

```javascript
let boxes = document.querySelectorAll(".box");
```

Stores all board buttons.

---

### Reset Button

```javascript
let resetButton = document.querySelector("#reset");
```

Used for restarting the game.

---

### Current Turn

```javascript
let turnO = true;
```

Controls whose turn it is.

```text
true  → O
false → X
```

---

## Winning Patterns

```javascript
const arrs = [
 [0,1,2],
 [0,4,8],
 [0,3,6],
 [1,4,7],
 [2,4,6],
 [2,5,8],
 [3,4,5],
 [6,7,8]
];
```

Represents all valid winning combinations.

---

## Player Move

```javascript
boxes.forEach((box)=>{
    box.addEventListener("click", ()=>{})
})
```

When a player clicks:

1. Symbol is added.
2. Turn changes.
3. Cell becomes disabled.
4. Winner check runs.

Example:

```javascript
box.innerText = "O";
```

or

```javascript
box.innerText = "X";
```

---

## checkWInner()

```javascript
const checkWInner = ()=>{}
```

Checks all winning patterns.

Example:

```javascript
if(pos1Val === pos2Val &&
   pos2Val === pos3Val)
```

If a winner exists:

```javascript
Winner Player O
```

or

```javascript
Winner Player X
```

is displayed.

---

## boxDisabled()

```javascript
const boxDisabled = ()=>{}
```

Disables all cells after victory.

---

## boxEnable()

```javascript
const boxEnable = ()=>{}
```

Resets:

- Board values
- Disabled state
- Winner message
- Background color

---

## Reset Functionality

```javascript
resetButton.addEventListener(
    "click",
    boxEnable
);
```

Allows users to start a new game.

---

## Issues Found

### 1. Board Starts With Numbers

Current HTML:

```html
<button class="box">1</button>
```

Because winner logic checks:

```javascript
if(pos1Val != "")
```

numbers already exist before gameplay.

Recommended:

```html
<button class="box"></button>
```

for all 9 cells.

---

### 2. Unused reset() Function

Current:

```javascript
const reset = ()=>{
    turnO = true;
    boxEnable()
}
```

Function is never called.

Recommended:

```javascript
resetButton.addEventListener("click", reset);
```

---

### 3. No Draw Detection

Current game only checks winners.

Add:

```javascript
if(allCellsFilled && noWinner)
```

Display:

```text
Match Draw
```

---

### 4. Global Loop Variable

Current:

```javascript
for(box of boxes)
```

Recommended:

```javascript
for(let box of boxes)
```

Avoids creating global variables.

---

### 5. Unrelated Test Code

Current:

```javascript
const dividend = 200;
const divisor = 20;
const result = Math.floor(dividend / divisor);
console.log(result);
```

This code is unrelated to the game and should be removed.

---

### 6. Spelling Issues

Current:

```javascript
checkWInner()
```

Recommended:

```javascript
checkWinner()
```

---

### 7. Reset Doesn't Restore Turn

Current reset button directly calls:

```javascript
boxEnable()
```

which doesn't explicitly restore:

```javascript
turnO = true;
```

Recommended:

```javascript
reset();
```

---

## Suggested Enhancements

### Draw Detection

Show:

```text
Game Draw
```

when board fills without a winner.

---

### New Game Button

The HTML already contains:

```html
<!-- <button id="new-game"> -->
```

Enable and implement it.

---

### Scoreboard

Track:

```text
Player O Wins
Player X Wins
Draws
```

---

### Sound Effects

Add click and win sounds.

---

### Responsive Design

Improve layout for mobile screens.

---

## Learning Concepts

This project demonstrates:

- DOM Manipulation
- Event Handling
- Arrays
- Game Logic
- State Management
- Winner Detection Algorithms

---

## Author

Tic Tac Toe project built for learning JavaScript game development and interactive DOM applications.
