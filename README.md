# Ambition Box — Login Page

A simple, lightweight, WordPress-inspired HTML login page. Zero dependencies. Works in any browser. Just clone and open.

---

## Preview

The login page features a centered card layout with:

- Avatar/logo image display
- Username or email address input
- Password input
- "Remember Me" checkbox
- Styled login button
- "Lost your password?" link
- "Back to Blog" navigation

---

## Quick Start

### Option 1: Clone & Open

```bash
git clone https://github.com/<your-username>/ambition-box.git
cd ambition-box
```

Open `ambition.html` in any web browser — that's it!

### Option 2: Download

1. Download the repository as a ZIP file
2. Extract the contents
3. Open `ambition.html` in your browser

> **Important:** Keep `image.bmp` in the same folder as `ambition.html` for the avatar image to display correctly.

---

## Features

| Feature | Details |
|---------|---------|
| **Zero Dependencies** | No npm, no CDN, no frameworks — pure HTML & CSS |
| **Single File** | All styling is embedded in the HTML file |
| **Cross-Browser** | Works in Chrome, Firefox, Safari, Edge, and IE 11 |
| **No Server Required** | Opens directly via `file://` protocol |
| **BMP Image Format** | Ensures compatibility with IE/Edge browsers |
| **Lightweight** | Minimal file size, instant page load |

---

## Technology

| Component | Technology |
|-----------|-----------|
| Markup | HTML5 |
| Styling | CSS (inline `<style>` block) |
| Fonts | System fonts (Arial, Helvetica, sans-serif) |
| Image | BMP format (150×150px avatar) |
| JavaScript | None |
| Build Tools | None |

---

## File Structure

```
ambition-box/
├── ambition.html        # Login page (HTML + embedded CSS)
├── image.bmp            # Avatar/logo image
├── README.md            # This file
├── PROJECT_SCOPE.md     # Project scope & objectives
├── PLAN.md              # Development plan & timeline
├── TODO.md              # Task tracking & backlog
├── CONTRIBUTING.md      # How to contribute
└── CHANGELOG.md         # Version history
```

---

## Documentation

| Document | Description |
|----------|-------------|
| [PROJECT_SCOPE.md](PROJECT_SCOPE.md) | Project objectives, deliverables, constraints, assumptions, and success criteria |
| [PLAN.md](PLAN.md) | Phased development plan with timeline, technical decisions, and risk management |
| [TODO.md](TODO.md) | Actionable task list organized by phase and priority |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution guidelines, style guide, and pull request process |
| [CHANGELOG.md](CHANGELOG.md) | Version history and release notes |

---

## Browser Compatibility

| Browser | Supported | Notes |
|---------|-----------|-------|
| Google Chrome | ✅ | Latest version |
| Mozilla Firefox | ✅ | Latest version |
| Safari | ✅ | Latest version |
| Microsoft Edge | ✅ | Latest version |
| Internet Explorer 11 | ✅ | BMP image format ensures compatibility |

---

## Customization

Since this is a single HTML file, customization is straightforward:

- **Logo/Avatar** — Replace `image.bmp` with your own image (keep BMP format for IE support)
- **Colors** — Edit the hex values in the `<style>` block (e.g., `#21759b` for button color)
- **Text** — Edit labels, links, and placeholder text directly in the HTML
- **Fonts** — Modify the `font-family` property in the `body` CSS rule

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:

- Setting up the project locally
- Code style and conventions
- Submitting pull requests
- Reporting issues

---

## License

This project is open source. See the repository for license details.

---

*Built with simplicity in mind. No frameworks. No build steps. Just HTML & CSS.*
