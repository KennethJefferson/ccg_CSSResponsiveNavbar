# CSS Responsive Navigation Bar

A responsive CSS navigation bar implementation featuring hover effects, active state styling, fixed position, and dropdown menu functionality.

## Project Overview

This project demonstrates essential CSS techniques for creating professional navigation bars used in modern web development. It covers the fundamental concepts taught in the Coursera Java Fullstack Developer Specialization course.

## Features

- **Fixed Position Navigation** - Navbar stays at the top while scrolling
- **Horizontal Menu Layout** - Uses CSS float for horizontal item arrangement
- **Active State Styling** - Visual indication of current page/section
- **Hover Effects** - Interactive color changes on mouse hover
- **Dropdown Menus** - Nested menus that appear on hover
- **Responsive Design** - Mobile-friendly layout with media queries
- **Smooth Transitions** - CSS transitions for polished interactions

## Tech Stack

- **HTML5** - Semantic markup structure
- **CSS3** - Styling with modern properties

## Quick Start

1. Clone or download this project
2. Open `index.html` in your web browser
3. No build process or dependencies required!

```bash
# Simply open the HTML file
open index.html
# Or use a live server for development
npx live-server
```

## File Structure

```
Project_CSSResponsiveNavbar/
├── index.html          # Main HTML file with navigation structure
├── styles.css          # All CSS styles for the navigation bar
├── README.md           # Project documentation (this file)
├── USAGE.md            # Detailed usage guide
├── CHANGELOG.md        # Version history
└── CLAUDE.md           # AI assistant instructions
```

## Key CSS Concepts Demonstrated

### 1. Fixed Positioning
```css
.navbar {
    position: fixed;
    top: 0;
    width: 100%;
    z-index: 1000;
}
```

### 2. Float-based Layout
```css
.navbar li {
    float: left;
}
```

### 3. Active State Styling
```css
.navbar li a.active {
    background-color: greenyellow;
    color: black;
}
```

### 4. Hover Effects
```css
.navbar li a:hover:not(.active) {
    background-color: antiquewhite;
    color: black;
}
```

### 5. Dropdown on Hover
```css
.dropdown:hover .dropdown-content {
    display: block;
}
```

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Learning Objectives

After studying this project, you will understand:

1. How to transform an unordered list into a navigation bar
2. How to use `position: fixed` for sticky navigation
3. How to create hover effects with CSS transitions
4. How to implement dropdown menus using CSS only
5. How to style active/current page indicators
6. How to use `z-index` for layering elements
7. Basic responsive design principles

## Related Topics

- CSS Flexbox (modern alternative to float)
- CSS Grid Layout
- JavaScript for mobile hamburger menus
- CSS Custom Properties (variables)
- Accessibility (ARIA) for navigation

## Course Reference

This project is based on lectures from:
- **Course**: Frontend Development for Java Full Stack
- **Module**: Introduction to HTML & CSS
- **Section**: CSS Design
- **Lectures**:
  - CSS Navigation Bar
  - CSS Dropdowns

## License

Educational project for learning purposes.

---

*Built as part of the Coursera Java Fullstack Developer Specialization*
