# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Desktop View](./screentshots/desk.png)

![Desktop View - Hover State](./screentshots/desk-hover.png)

### Links

- Solution URL: [GitHub Repository](https://github.com/kjyothindrapavan/frontendmentor-00000011-profile-card)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (CSS variables)
- Flexbox
- Mobile-first workflow
- Google Fonts (Inter family)

### What I learned

Through this project, I strengthened my understanding of:

- **CSS Custom Properties**: Implemented a comprehensive design system using CSS variables for colors, spacing, and typography
```css
body {
    --color-green: hsl(75, 94%, 57%);
    --color-white: hsl(0,0%,100%);
    --color-grey-700: hsl(0, 0%, 20%);
    --spacing-500: 2.5rem;
    --spacing-300: 1.5rem;
}
```

- **Hover States**: Created smooth transitions for interactive elements
```css
.profile-card-content a:hover {
    color: var(--color-grey-700);
    background-color: var(--color-green);
}
```

- **Responsive Design**: Used media queries to adapt layout from mobile (375px) to desktop (1440px) breakpoints

### Continued development

Areas I want to focus on in future projects:

- Advanced CSS animations and transitions
- Accessibility improvements (ARIA labels, keyboard navigation)
- CSS Grid layouts alongside Flexbox
- Progressive enhancement techniques

## Author

- Frontend Mentor - [@kjyothindrapavan](https://www.frontendmentor.io/profile/kjyothindrapavan)
- GitHub - [@kjyothindrapavan](https://github.com/kjyothindrapavan)
