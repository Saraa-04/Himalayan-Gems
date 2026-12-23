# Himalayan Gems ⛰

A responsive travel guide to twelve hidden places in the Indian Himalayas, built with **Bootstrap 5.3** and vanilla JavaScript. No build step: it is plain HTML, CSS and JS.

**Live demo:** https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/

![Home page](docs/screenshot-home.jpg)

<p>
  <img src="docs/screenshot-destinations.jpg" width="49%" alt="Destination cards with difficulty filters">
  <img src="docs/screenshot-details.jpg" width="49%" alt="Details modal for a destination">
</p>
<p>
  <img src="docs/screenshot-dark.jpg" width="49%" alt="Dark theme">
  <img src="docs/screenshot-mobile.jpg" width="24%" alt="Mobile layout">
</p>

## Features

- **Data-driven page:** all twelve destinations live in one `gems` array. The cards, the comparison table and the trip-planner dropdown are generated from it, so adding a place is a single edit.
- **Filters:** by difficulty (Easy / Moderate / Hard) with a button group, and by region from the navbar menu.
- **Details modal:** one Bootstrap modal, filled with whichever destination you open.
- **Comparison table** with progress bars showing how demanding each place is.
- **Trip planner:** a form (text, select, range slider, radio buttons) whose plans are saved in `localStorage`. You can list them, delete one, or clear all. User input is inserted with `textContent`, never `innerHTML`, so it can't inject HTML.
- **Dark mode:** follows the visitor's system setting on the first visit, and remembers a manual choice. The theme is applied in `<head>` so there is no white flash.
- **Bootstrap components used:** sticky navbar with scrollspy, fading carousel, grid and utilities, cards, tabs, accordion, list groups, tooltip, toast, alert, modal.
- **Responsive:** checked from 390 px phones to 1440 px desktops, with no horizontal scrolling.

## What I practised

- Bootstrap's grid, utility classes and theming with CSS variables (`data-bs-theme`)
- Rendering UI from data with template strings and DOM methods
- Persisting state safely: `localStorage` access is wrapped in `try/catch`, and corrupted data is ignored instead of breaking the page
- Basic accessibility: `aria-label`s, `aria-live` for the filter note, `aria-pressed` on filter buttons, alt text, labelled form fields
- Performance: photos resized from about 24 MB to about 4 MB, lazy-loaded cards, pinned CDN versions with integrity (SRI) hashes

## Run it locally

No install needed. Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

An internet connection is needed for Bootstrap and the Spectral font, which load from CDNs.

## Deploy

GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**. The site appears at the URL above after a minute.

## Project structure

```
index.html      the whole site (markup, styles, script)
images/         resized photos (hero slides p1-p3, one per destination)
docs/           screenshots used in this README
```

## Roadmap

- [ ] Move the destination data into a database behind an Express API
- [ ] User accounts, so saved plans follow you across devices
- [ ] Rebuild the front end in React with React Router

## Notes

Facts (altitudes, seasons, permit rules) are approximate and written for learning purposes. Check current conditions with local authorities before travelling.

**Photo credits:** _add your line here, e.g. "All photos taken by me" or the source and licence of each photo._
