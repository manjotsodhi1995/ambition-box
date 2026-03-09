# Changelog

All notable changes to the Ambition Box project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

### Planned

- HTML5 structural improvements (DOCTYPE, meta tags, semantic elements)
- Accessibility enhancements (ARIA labels, proper label associations)
- Responsive design with mobile and tablet breakpoints
- CSS visual polish (hover states, focus styles, box shadows)
- Cross-browser QA testing

---

## [1.0.0] — 2026-03-09

### Added

- **Project Documentation**
  - `PROJECT_SCOPE.md` — Project scope definition with objectives, deliverables, constraints, and success criteria
  - `PLAN.md` — Phased development plan with timeline, technical decisions, and risk management
  - `TODO.md` — Comprehensive task tracking organized by phase and priority
  - `CONTRIBUTING.md` — Contribution guidelines with style guide, PR process, and development principles
  - `CHANGELOG.md` — This changelog file for tracking version history

### Changed

- `README.md` — Enhanced with comprehensive project overview, features list, setup instructions, documentation index, and technology details

---

## [0.1.0] — Initial Release

### Added

- `ambition.html` — WordPress-inspired login page with:
  - Username/email input field
  - Password input field
  - "Remember Me" checkbox
  - Styled login button (blue, `#21759b`)
  - "Lost your password?" link placeholder
  - "Back to Wishup Blog" navigation link
  - Centered card layout with white background on grey (`#d1d1d1`)
  - Avatar/logo image display (150×150px)
  - Inline CSS styling (no external dependencies)
- `image.bmp` — Avatar image in BMP format for IE/Edge browser compatibility
- `README.md` — Basic project description with setup notes

### Technical Notes

- Single-file HTML with embedded `<style>` block
- System fonts: Arial, Helvetica, sans-serif
- BMP image format chosen for Internet Explorer compatibility
- No JavaScript dependencies
- No external CSS frameworks
- Works via `file://` protocol (no server required)

---

## Version History Summary

| Version | Date | Highlights |
|---------|------|------------|
| 1.0.0 | 2026-03-09 | Full project documentation suite |
| 0.1.0 | Initial | Login page with basic styling |

---

*To propose changes, see [CONTRIBUTING.md](CONTRIBUTING.md).*
