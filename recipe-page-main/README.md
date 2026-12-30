# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)


## Overview

### Screenshot

![](./assets/images/screenshot.png)

### Links

- Solution URL: [Add solution URL here](https://www.frontendmentor.io/profile/DA-IsaacUdofia)
- Live Site URL: [Add live site URL here](https://da-isaacudofia.github.io/recipe-page-main/recipe-page-main///)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

Working through this project deepened my understanding of semantic HTML containers and accessible data tables. Using <ul> for unordered ingredients, <ol> for sequential cooking instructions, and <th scope="row"> inside the Nutrition <table> keeps the document meaningful for screen readers while giving clean styling hooks.
I also practiced building a true mobile-first transition—starting with a full-bleed hero image on mobile viewports and expanding into a padded, rounded card at 768px—along with styling custom list markers (::marker) and single-border table rows (tr:not(:last-child)):



```css
table {
  width: 100%;
  border-collapse: collapse;
}

tr:not(:last-child) {
  border-bottom: 1px solid var(--Stone-150);
}

th {
  font-weight: 400;
  padding-left: 32px;
  padding-block: 12px;
  width: 50%;
}

td {
  color: var(--Brown-800);
  font-weight: 700;
  padding-block: 12px;
  width: 50%;
}
```

### Continued development

In future projects, I want to continue refining:
- Structuring semantic HTML containers intentionally before writing any CSS
- Managing fluid spacing and typography scales across mobile, tablet, and desktop breakpoints
- Maintaining clean, single-project Git repositories with descriptive commit messages

### Useful resources

- [MDN Web Docs - ::marker](https://developer.mozilla.org/en-US/docs/Web/CSS/::marker) - Helpful guide for coloring and styling list bullets and numbers cleanly without extra markup.

### AI Collaboration

I used an AI assistant during this build to review my semantic HTML structure (<section>, <ol> vs. <ul>, and <th scope="row">) and configure local @font-face rules for Young Serif and Outfit.

- Gemini

## Author

- Frontend Mentor - [@DA_IsaacUdofia](https://www.frontendmentor.io/profile/DA_IsaacUdofia)
- Twitter - [@DA_IsaacUdofia](https://www.twitter.com/DA_IsaacUdofia)



