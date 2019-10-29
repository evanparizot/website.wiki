**Table of Contents**:
- [General](#General)
    * [Pages](#Pages)
    * [State](#State)
    * [Styling](#Styling)
- [Pathfinder](#Pathfinder)
    * [State](#State-1)

---

## General
This encompases the general look and feel of the website. It includes things like what pages to have in the website, animations, styling, NgRx state of the application and other general things.

### Pages
- Home Page
- About Page
- Projects Page
- Settings Page?

### State
- Settings State 
    - Current theme
    - Load from local storage

### Styling
- Themes
    - Light Theme (default?)
    - Dark Theme
    - High Contrast?
    - Theme switching

- Animation
    - Page transition animation
    - Page child elements animation after page animation
    - Button animations
    - Hover animations

## Pathfinder
This is a specific project feature for finding paths through a set grid. Pathfinding with javascript is something that has been done already, but this implementation hopefully puts a spin on things with an implementation with Angular and NgRx to manage state.

### State
- Manage the state of all nodes on the page and their state (selected,  traversable, start node, end node)
