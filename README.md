# Introduction to HTML, CSS & JavaScript

A simple demo project for teaching the fundamentals of web development.

## Project Structure

```
Web_intro_HTML_CSS/
├── index.html   — HTML structure with instructional comments
├── style.css    — CSS styling with instructional comments
└── README.md    — This file
```

## What This Demo Covers

### HTML (HyperText Markup Language)
- Page skeleton: `<!DOCTYPE>`, `<html>`, `<head>`, `<body>`
- Metadata: `<meta>`, `<title>`, `<link>`
- Semantic tags: `<header>`, `<nav>`, `<section>`, `<footer>`
- Text content: `<h1>`–`<h6>`, `<p>`
- Links & lists: `<a>`, `<ul>`, `<li>`
- Containers: `<div>`
- Forms: `<form>`, `<label>`, `<input>`, `<textarea>`, `<button>`
- Attributes: `id`, `class`, `href`, `type`, `placeholder`, `for`

### CSS (Cascading Style Sheets)
- Selectors: element, class (`.btn`), id (`#about`), descendant (`nav ul a`), pseudo-class (`:hover`)
- Box Model: `margin`, `padding`, `border`, `content`
- Typography: `font-family`, `font-size`, `font-weight`, `line-height`, `color`
- Layout: Flexbox (`display: flex`, `justify-content`, `align-items`, `flex-wrap`, `gap`)
- Backgrounds: solid colors, `linear-gradient()`
- Visual effects: `border-radius`, `box-shadow`
- Centering: `margin: 0 auto`, `text-align: center`
- Responsive design: `@media` queries
- Units: `px`, `rem`, `%`

### JavaScript (basics)
- Selecting elements: `document.getElementById()`
- Event handling: `addEventListener("submit", ...)`
- Preventing default behavior: `event.preventDefault()`
- Reading input values: `element.value`
- Displaying output: `element.innerHTML`
- Template literals: `` `Hello ${name}` ``
- Console logging: `console.log()`

## How to Use

1. Download or clone this project
2. Open `index.html` in any web browser
3. Read the comments in `index.html` and `style.css` for detailed explanations
4. Try the contact form — submitted data will appear on the page and in the browser console (F12 → Console)

## For Students

- **Read the source code** — every section has comments explaining what each tag and property does
- **Experiment** — change values in `style.css` (colors, sizes, spacing) and refresh to see the effect
- **Use DevTools** — right-click any element → "Inspect" to see its HTML and CSS live in the browser

## Topics for Practice

1. Change the color scheme (edit hex values in `style.css`)
2. Add a fourth card to the Features section
3. Add a new section (e.g., "Gallery" with images using `<img>`)
4. Add more form fields (e.g., a `<select>` dropdown)
5. Make the navigation responsive (hide links on small screens)
