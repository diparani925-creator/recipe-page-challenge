# Frontend Mentor - Recipe page solution

A responsive solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm), built with semantic HTML5 and modern mobile-first CSS.

![Recipe page preview](./preview.jpg)

## Overview

### Features

- **Semantic HTML5 structure** using `<main>`, `<article>`, `<header>`, `<section>` (with `aria-labelledby`), `<ul>`, `<ol>`, and `<table>` (with a visually hidden `<caption>` and `<th scope="row">`).
- **Responsive mobile-first layout** matching both the `375px` mobile design (edge-to-edge hero image) and the `1440px` desktop design (centered `736px` rounded card over a `Stone 100` backdrop), scaling cleanly down to `320px`.
- **Self-hosted typography** using local `@font-face` declarations for **Young Serif** (`400`) and **Outfit** (`400`, `600`, `700`).
- **Custom list styling** with vertically centered bullet markers for Preparation time and Ingredients, plus bold `Brown 800` counters with hanging indents for Instructions.
- **Accessible color contrast** and explicit image dimensions (`width="1312" height="600"`) with descriptive `alt` text.

### Project Structure

```text
├── assets/
│   ├── fonts/
│   │   ├── outfit/
│   │   └── young-serif/
│   └── images/
│       ├── favicon-32x32.png
│       └── image-omelette.jpeg
├── design/
│   ├── desktop-design.jpg
│   └── mobile-design.jpg
├── index.html
├── style.css
├── style-guide.md
├── preview.jpg
└── README.md
```

## Built With

- Semantic HTML5
- CSS3 (custom properties, Flexbox, `aspect-ratio`, CSS counters)
- Mobile-first responsive workflow
- Self-hosted variable/static fonts (`Young Serif` and `Outfit`)

## Running Locally

Open `index.html` directly in any modern web browser, or serve the folder with a local static server. No build step or package installation is required.

## Author

- **Dipa Rani**
- Challenge by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge)
