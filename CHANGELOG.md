# Changelog

All notable changes to this project are documented in this file, following
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [1.2.0] - 2026-12-04

### Added

- Embedded About the Product video in a new "Video" section linked from the menu.
- Notice in English that the interactive demo is available in Spanish only; the demo declares `lang="es"`.
- Undo action after marking an alert as reviewed.

### Fixed

Findings from the heuristic evaluation (report section 6.2.3):

- #1 WO and component fields show a specific error message linked with `aria-describedby`.
- #2 Language switch no longer leaves the demo unexplained in English.
- #3 Process alerts stay on screen until closed; every notification has a close button.
- #4 "Marcar como revisada" can be undone.
- #5 "Descargar PDF" renamed to "Imprimir o guardar PDF", with a hint before the print dialog.
- #6 Live parameters show as one card per parameter below 560 px.
- #8 "Simular desviación" moved to a separate "Controles de la demo" box.

## [1.1.0] - 2026-11-15

### Changed

- Project organized into `public/` with `assets/styles`, `assets/scripts` and `assets/images`.
- Stylesheet renamed to `styles.css` and script to `main.js`.
- README with project information, authors, target segments and main features.

### Added

- `favicon.ico` in `public/`.
- Root `index.html` that redirects GitHub Pages to `public/`.

## [1.0.0] - 2026-11-15

### Added

- Project setup: design tokens, base styles, shared components and DOM helpers.
- Sticky header with mobile menu (US52, US53) and ES/EN language switch (US55).
- Hero with value proposition (US48), core features (US49) and benefits by segment (US50).
- Plans (US47), demo request form (US51) and newsletter subscription (US54).
- Interactive demo, operator profile: shift summary and session start (US01–US06).
- Interactive demo, operator alerts, diagnosis and recommended action (US08–US18).
- Interactive demo, quality profile: supervision, traceability, reports, equipment and recipes
  (US07, US11, US12, US19–US31, US42–US44).
- Interactive demo, Asset Owner profile (US32–US40, US56).
- Gherkin acceptance tests for the 52 implemented user stories.
