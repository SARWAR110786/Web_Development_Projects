# Profile Card Design

## Overview

Profile Card Design is a modern front-end UI project built using HTML and CSS.

The project displays a professional social media profile card that includes:

- Profile picture
- Name and profession
- Social media icons
- Follow and Message buttons
- Social statistics (Likes, Messages, Shares)

The design uses a clean card layout with rounded corners, shadows, and a modern color scheme.

---

## Technologies Used

- HTML5
- CSS3
- Boxicons
- Google Fonts (Poppins)

---

## Project Structure

```text
Card-Design-main/
│
├── index.html      # Card structure
├── style.css       # Styling
└── pra.js          # JavaScript file (currently empty)
```

---

## Features

### Profile Section

Displays:

- Profile image
- User name
- Job title

Example:

```html
<span class="name">Coder</span>
<span class="job">Programmer & Developer</span>
```

---

### Social Media Buttons

Uses Boxicons icons:

```html
Facebook
Twitter
GitHub
Instagram
```

Example:

```html
<i class='bx bxl-facebook'></i>
```

Each icon is placed inside a circular button.

---

### Action Buttons

Two action buttons:

```html
FOLLOW ME
MESSAGE
```

Used to simulate social networking actions.

---

### Analytics Section

Displays:

```text
60K Likes
20K Messages
12K Shares
```

Using:

```html
<i class='bx bx-heart'></i>
<i class='bx bx-message'></i>
<i class='bx bx-share'></i>
```

---

## HTML Structure

### Main Card

```html
<div class="profile-card">
```

Acts as the main container.

Contains:

- Header section
- Image
- User information
- Social links
- Buttons
- Analytics

---

### Profile Image

```html
<div class="image">
    <img class="profile-img">
</div>
```

Purpose:

- Displays circular profile photo.
- Adds border styling.

---

### User Information

```html
<div class="box-data">
```

Contains:

```html
name
job title
```

---

### Social Links

```html
<div class="media-button">
```

Contains multiple social icons.

---

### Analytics

```html
<div class="analytic">
```

Displays engagement statistics.

---

## CSS Explanation

### Global Reset

```css
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}
```

Ensures consistent layout.

---

### Body Layout

```css
display:flex;
justify-content:center;
align-items:center;
height:100vh;
```

Centers card vertically and horizontally.

---

### Profile Card

```css
.profile-card{
    max-width:370px;
}
```

Features:

- White background
- Rounded corners
- Shadow effect

---

### Header Overlay

```css
.profile-card::before
```

Creates the blue top banner.

---

### Circular Profile Image

```css
border-radius:50%;
```

Used on:

```css
.image
.profile-img
```

---

### Social Buttons

```css
.media-button .link
```

Creates circular icon buttons.

---

### Action Buttons

```css
.buttons .button
```

Includes:

- Hover animation
- Rounded corners
- Blue background

---

### Analytics Layout

```css
display:flex;
```

Places statistics side-by-side.

---

## Issues Found

### 1. Empty JavaScript File

```text
pra.js
```

Currently contains no code.

If JavaScript is not required, remove the file.

---

### 2. Typographical Errors

Current:

```html
COder
PRogrammer & Developer
```

Recommended:

```html
Coder
Programmer & Developer
```

---

### 3. Invalid Font Weight Usage

Current:

```css
font-weight: 800px;
```

Font weight should not use px.

Correct:

```css
font-weight: 800;
```

Appears multiple times:

```css
.name
.job
.button
```

---

### 4. Missing Accessibility

Current:

```html
<img alt="">
```

Recommended:

```html
<img alt="Profile Picture">
```

---

### 5. Empty Links

Current:

```html
href="#"
```

Replace with actual social profile URLs.

---

## Suggested Enhancements

### Add JavaScript Interactions

Example:

```javascript
Follow button counter
```

---

### Dark Mode

Add:

```css
dark theme toggle
```

---

### Animated Statistics

Use JavaScript counters.

---

### Responsive Improvements

Add media queries:

```css
@media(max-width:768px)
```

---

### Dynamic User Data

Load profile data from:

- JSON
- API
- Database

---

## Application Flow

```text
Page Loads
      ↓
Profile Card Appears
      ↓
User Views Information
      ↓
Social Buttons Available
      ↓
Action Buttons Clicked
```

---

## Learning Concepts

This project demonstrates:

- HTML Card Layouts
- CSS Flexbox
- Pseudo Elements
- Responsive Design Basics
- UI Component Design
- Icon Libraries Integration

---

## Author

Profile Card Design project created for practicing modern frontend UI development using HTML and CSS.
