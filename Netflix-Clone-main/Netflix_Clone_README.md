# Netflix Clone

## Overview

Netflix Clone is a front-end recreation of the Netflix landing page built using HTML and CSS.

The project focuses on replicating the visual design of Netflix's homepage, including:

- Hero section
- Navigation bar
- Feature sections
- Embedded promotional videos
- FAQ section
- Footer links
- Responsive layout concepts

This is a static UI project and does not include authentication, streaming functionality, or backend services.

---

## Technologies Used

- HTML5
- CSS3
- Flexbox
- CSS Grid

---

## Project Structure

```text
Netflix-Clone-main/
│
├── index.html
├── style.css
├── bg.jpg
├── logo.svg
├── tv.png
├── mobile-0819.jpg
├── video 1.m4v
└── video 2.m4v
```

---

## Features

### Navigation Bar

Contains:

- Netflix logo
- Language button
- Sign In button

```html
<nav>
``

Purpose:

Provides the top navigation similar to Netflix.

---

### Hero Section

Displays:

```text
Unlimited films, TV programmes and more
Watch anywhere. Cancel at any time.
```

Includes:

```html
<input>
<button>Get Started</button>
```

Used to imitate Netflix email signup.

---

### TV Feature Section

Shows:

```text
Enjoy on your TV
```

Includes:

- TV image
- Auto-playing video

```html
<video autoplay loop muted>
```

Purpose:

Demonstrates video playback inside a TV frame.

---

### Download Section

Displays:

```text
Download your programmes to watch offline
```

Uses image content similar to Netflix's mobile experience section.

---

### Kids Profile Section

Displays:

```text
Create profiles for children
```

Highlights profile functionality for kids.

---

### FAQ Section

Contains common questions:

```text
What is Netflix?
What can I watch on Netflix?
How much does Netflix cost?
```

Each item is styled as:

```html
<div class="faqbox">
```

---

### Footer

Contains multiple support links arranged using CSS Grid.

Example:

```text
FAQ
Help Centre
Account
Media Centre
```

---

## HTML Structure

### Main Container

```html
<div class="main">
```

Contains:

- Background image
- Navigation
- Hero section
- Overlay

---

### Overlay Layer

```html
<div class="box"></div>
```

Purpose:

Creates dark transparent overlay over the background image.

---

### Feature Sections

```html
<section class="flex">
```

Uses Flexbox to align:

- Text
- Images
- Videos

---

### FAQ Container

```html
<section class="faq">
```

Displays frequently asked questions.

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

### Background Image

```css
.main{
    background-image:url(bg.jpg);
}
```

Creates Netflix-style hero background.

---

### Hero Content

```css
.hero{
    display:flex;
    flex-direction:column;
}
```

Centers text vertically and horizontally.

---

### Buttons

#### Sign In

```css
.btn-red-s
```

Small red Netflix button.

#### Get Started

```css
.btn-red
```

Large CTA button.

---

### Feature Layout

```css
.flex{
    display:flex;
}
```

Used for:

- Text content
- Images
- Videos

---

### Footer Layout

```css
.footer{
    display:grid;
    grid-template-columns:1fr 1fr 1fr 1fr;
}
```

Creates 4-column footer.

---

## Application Flow

```text
User opens page
        ↓
Background loads
        ↓
Hero section displayed
        ↓
Feature sections shown
        ↓
FAQ section displayed
        ↓
Footer links displayed
```

---

## Issues Found

### 1. Invalid CSS

Current:

```css
background-size: (max-width 1200px 100vh);
```

Invalid syntax.

Recommended:

```css
background-size: cover;
```

---

### 2. Typo

Current:

```html
Email Adress
```

Should be:

```html
Email Address
```

---

### 3. Accessibility Improvements

Add labels:

```html
<label>Email Address</label>
```

for form fields.

---

### 4. FAQ Interactivity Missing

Currently FAQ items are static.

Suggested:

```javascript
click → expand answer
```

using JavaScript accordion behavior.

---

### 5. Mobile Responsiveness

Add:

```css
@media(max-width:768px)
```

to improve mobile layout.

---

## Suggested Improvements

### Fully Responsive Design

Use:

```css
media queries
```

for tablets and mobile devices.

---

### FAQ Accordion

Show/hide answers on click.

---

### Authentication Pages

Create:

- Login page
- Sign Up page

---

### Movie Cards

Add:

```text
Trending
Popular
Top Rated
```

sections.

---

### Backend Integration

Use:

- Node.js
- Express
- MongoDB

for user authentication and content management.

---

## Learning Concepts

This project demonstrates:

- HTML Layout Design
- CSS Flexbox
- CSS Grid
- Background Overlays
- Video Embedding
- Landing Page Design
- Responsive UI Development

---

## Author

Netflix Clone project created for practicing modern frontend web development and UI recreation techniques.
