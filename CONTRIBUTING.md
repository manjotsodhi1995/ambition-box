# Contributing to Ambition Box

Thank you for your interest in contributing to the Ambition Box login page project! This document provides guidelines and instructions for contributing.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Guidelines](#development-guidelines)
- [Pull Request Process](#pull-request-process)
- [Style Guide](#style-guide)
- [Reporting Issues](#reporting-issues)

---

## Code of Conduct

By participating in this project, you agree to maintain a respectful and inclusive environment. Please:

- Be respectful and constructive in all communications
- Welcome newcomers and help them get started
- Focus on what is best for the project and community
- Accept constructive criticism gracefully

---

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A text editor (VS Code, Sublime Text, Notepad++, or any editor of your choice)
- Git installed on your machine
- Basic knowledge of HTML and CSS

### Setup

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/<your-username>/ambition-box.git
   cd ambition-box
   ```
3. **Open `ambition.html`** in your browser to verify it works
4. **Create a branch** for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```

---

## How to Contribute

### Types of Contributions Welcome

| Type | Description | Example |
|------|-------------|---------|
| **Bug Fixes** | Fix rendering issues, broken layouts | Fix unclosed HTML tags |
| **Accessibility** | Improve screen reader support, keyboard nav | Add ARIA labels |
| **Responsive Design** | Improve mobile/tablet layouts | Add media queries |
| **CSS Improvements** | Better styling, hover states, transitions | Add button hover effect |
| **Documentation** | Improve README, add guides | Update setup instructions |
| **Browser Compatibility** | Fix issues in specific browsers | IE 11 rendering fix |
| **Code Quality** | Clean up HTML/CSS structure | Semantic HTML improvements |

### What We're NOT Looking For

- JavaScript additions (keeping the project JS-free for now)
- External CSS framework integrations (Bootstrap, Tailwind, etc.)
- External font or icon library dependencies
- Backend/server-side code
- Build tool configurations (webpack, gulp, etc.)

---

## Development Guidelines

### Project Principles

1. **Zero Dependencies** — No external libraries, CDNs, or frameworks
2. **Single File** — All CSS stays in the `<style>` block within `ambition.html`
3. **Cross-Browser** — Changes must work in Chrome, Firefox, Safari, Edge, and IE 11
4. **BMP Images** — Use BMP format for images (IE/Edge compatibility)
5. **No Build Step** — The project must work by simply opening the HTML file

### File Structure

```
ambition-box/
├── ambition.html      # Main login page (HTML + CSS)
├── image.bmp          # Avatar/logo image
├── README.md          # Project overview
├── PROJECT_SCOPE.md   # Scope definition
├── PLAN.md            # Development plan
├── TODO.md            # Task tracking
├── CONTRIBUTING.md    # This file
└── CHANGELOG.md       # Version history
```

### Testing Your Changes

Before submitting a pull request, verify your changes:

1. **Open in browser** — Open `ambition.html` directly in your browser
2. **Check multiple browsers** — Test in at least Chrome and Firefox
3. **Check mobile** — Use browser DevTools to test responsive layouts
4. **Validate HTML** — Run through the [W3C Validator](https://validator.w3.org/)
5. **Validate CSS** — Run through the [W3C CSS Validator](https://jigsaw.w3.org/css-validator/)
6. **Visual comparison** — Ensure your changes don't break the existing layout

---

## Pull Request Process

### Before Submitting

- [ ] Your code follows the [Style Guide](#style-guide) below
- [ ] You've tested in at least 2 browsers
- [ ] HTML validates without errors
- [ ] CSS validates without errors
- [ ] You've updated documentation if needed
- [ ] Your branch is up to date with `main`

### Submitting a PR

1. **Push your branch** to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
2. **Open a Pull Request** against the `main` branch
3. **Fill in the PR template** with:
   - What changes you made and why
   - Screenshots (before/after) if visual changes
   - Browsers tested
   - Any related issues
4. **Wait for review** — Maintainers will review and provide feedback

### PR Title Convention

Use clear, descriptive titles:

```
fix: correct unclosed div tag in login form
feat: add responsive media queries for mobile
docs: update README with setup instructions
style: improve button hover state
a11y: add aria-labels to form inputs
```

---

## Style Guide

### HTML

```html
<!-- Use lowercase for all tags and attributes -->
<input type="text" id="username" name="username">

<!-- Always include alt text for images -->
<img src="image.bmp" alt="Company Logo" class="avatar">

<!-- Use proper indentation (2 spaces) -->
<div class="container">
  <form>
    <label for="username">Username</label>
    <input type="text" id="username">
  </form>
</div>

<!-- Always close tags properly -->
<div>Content</div>  <!-- Correct -->
<div>Content         <!-- Wrong -->
```

### CSS

```css
/* Use lowercase and hyphens for class names */
.login-container { }   /* Correct */
.loginContainer { }     /* Wrong */
.LoginContainer { }     /* Wrong */

/* Group related properties */
.element {
  /* Positioning */
  position: relative;
  top: 0;

  /* Box model */
  width: 100%;
  padding: 10px;
  margin: 0;

  /* Typography */
  font-family: Arial, Helvetica, sans-serif;
  font-size: 15px;
  color: #333;

  /* Visual */
  background-color: white;
  border: 1px solid #ccc;
  border-radius: 4px;
}

/* Use consistent units */
padding: 10px 20px;    /* Correct: consistent px */
padding: 10px 1.5em;   /* Avoid: mixed units */
```

### Indentation

- Use **2 spaces** for indentation (no tabs)
- Indent nested HTML elements
- Indent CSS properties within rule blocks

### Colors

- Use hex color codes: `#21759b` (not `rgb()` or `hsl()` for consistency)
- Document any new colors added to the palette

### Comments

```html
<!-- Section: Login Form -->
```

```css
/* Button styles */
.button { }

/* Responsive: Mobile (max-width: 480px) */
@media (max-width: 480px) { }
```

---

## Reporting Issues

### Bug Reports

When reporting a bug, please include:

1. **Browser and version** (e.g., Chrome 120, Firefox 121)
2. **Operating system** (e.g., Windows 11, macOS Sonoma)
3. **Steps to reproduce** the issue
4. **Expected behavior** vs. **actual behavior**
5. **Screenshot** if it's a visual issue

### Feature Requests

When requesting a feature:

1. **Describe the feature** clearly
2. **Explain the use case** — why is this needed?
3. **Check the scope** — ensure it aligns with `PROJECT_SCOPE.md`
4. **Provide examples** or mockups if possible

---

## Questions?

If you have questions about contributing, feel free to open an issue with the `question` label. We're happy to help you get started!

---

*Thank you for helping make Ambition Box better!*
