# Frontend Mentor - FAQ Accordion Solution

This is a solution to the [FAQ accordion challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/faq-accordion-wyfF9vD7sH). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- Hide/Show the answer to a question when the question is clicked.
- Navigate the questions and hide/show answers using keyboard navigation alone (Accessibility).
- View the optimal layout for the interface depending on their device's screen size.
- See hover and focus states for all interactive elements.

### Screenshot

|            Desktop Version            |           Mobile Version            |            Active States            |
| :-----------------------------------: | :---------------------------------: | :---------------------------------: |
| ![desktop](./screenshots/desktop.png) | ![mobile](./screenshots/mobile.png) | ![active](./screenshots/active.png) |

### Links

- Solution URL: [Solution url](https://github.com/BaskoroR725/15-faq-accordion-main.git)
- Live Site URL: [Live site](https://baskoror725.github.io/15-faq-accordion-main/)

## My process

### Built with

- Semantic HTML5 markup (utilizing `<details>` and `<summary>`)
- CSS Custom Properties (Variables)
- Flexbox & CSS Grid
- Mobile-first workflow
- SASS/SCSS
- Fluid Typography using CSS `clamp()`

### What I learned

In this project, I focused on building an accessible accordion without relying on JavaScript. By using the native `<details>` element, I ensured that the component is accessible by default.

I also practiced a cleaner Sass architecture. For example, handling the state of the accordion using the `[open]` attribute:

```scss
.accordion[open] .accordion__question::after {
  background-image: url("../assets/images/icon-minus.svg");
  transform: rotate(180deg);
}
```

I implemented Fluid Typography to ensure the titles look great on both small and large screens without excessive media queries:

```scss
font-size: clamp(2.5rem, 6vw, 3.5rem);
```

## Author

- Baskoro Ramadhan
