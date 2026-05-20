# Frontend Mentor - Todo app solution

This is a solution to the [Todo app challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/todo-app-Su1_KokOW). The project focuses on building a responsive todo application with light/dark mode support and interactive task management features.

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
- [Getting started](#getting-started)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the app depending on their device's screen size
- See hover states for all interactive elements on the page
- Add new todos to the list
- Mark todos as complete
- Delete todos from the list
- Filter by all/active/completed todos
- Clear all completed todos
- Toggle light and dark mode

### Screenshot

![](./preview.jpg)

### Links

- Solution URL: [Add your Frontend Mentor solution URL here](https://www.frontendmentor.io/)
- Live Site URL: [Add your live site URL here](https://example.com)

## My process

### Built with

- Vue 3 (Options API)
- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Responsive layout with media queries
- Mobile-first workflow

### What I learned

Working on this challenge helped reinforce layout layering techniques for hero backgrounds and responsive content containers. I also practiced state-driven UI rendering with Vue by handling add, complete, delete, filter, and theme toggle interactions through computed properties and component methods.

One implementation detail I liked was using a computed property for filtered tasks:

```js
filteredTodos() {
  if (this.filter === 'Active') {
    return this.todos.filter((todo) => !todo.completed)
  }

  if (this.filter === 'Completed') {
    return this.todos.filter((todo) => todo.completed)
  }

  return this.todos
}
```

### Continued development

In future iterations, I want to:

- Add drag-and-drop reordering functionality
- Persist todos and theme preference with local storage
- Add keyboard-first accessibility enhancements for list actions
- Improve visual regression checks against design references

### Useful resources

- [Frontend Mentor challenge page](https://www.frontendmentor.io/challenges/todo-app-Su1_KokOW) - Project requirements and reference designs.
- [Vue.js documentation](https://vuejs.org/guide/introduction.html) - Helped with reactive state patterns and computed logic.
- [MDN CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) - Useful for implementing clean theme variables.

### AI Collaboration

No AI tools were used in building this project.

## Getting started

### Install dependencies

```bash
npm install
```

### Run development server

```bash
npm run serve
```

### Build for production

```bash
npm run build
```

### Lint project

```bash
npm run lint
```

## Author

- Frontend Mentor - [@rafi983](https://www.frontendmentor.io/profile/rafi983)
- GitHub - [@rafi983](https://github.com/rafi983)

## Acknowledgments

Thanks to Frontend Mentor for providing practical, design-driven frontend challenges.
