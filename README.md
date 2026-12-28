<p align="center">
  <img src="docs/images/banner.png" alt="Digital Ambassador: static, dependency-free website. HTML5, CSS, JavaScript" width="100%">
</p>

<p align="center">
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#front-end-notes">Front-end notes</a> ·
  <a href="#repository-layout">Layout</a> ·
  <a href="#development">Development</a>
</p>

A responsive single-page website, written without a framework.

## Tech stack

| Part | Technology |
|------|------------|
| Markup | HTML5, single page |
| Styling | CSS with custom properties, grid and flexbox |
| Behaviour | JavaScript with no dependencies |
| Hosting | Any static file host. There is no build step |

The top level also holds the configuration of a separate React prototype:
React 19, TypeScript 5.8, Vite 6, Tailwind CSS 4 and Express. Its source
isn't in this repository, so it doesn't build.

## Front-end notes

- **Design tokens.** Colours are custom properties on `:root`.
- **`IntersectionObserver`** marks the current menu item, reveals sections and starts the counters, so there are no scroll calculations for them.
- **The slider** supports autoplay, pause on hover, dots and swipe.
- **Each behaviour is its own closure,** so nothing leaks into the global scope.

## Repository layout

```
├── smart zambia website.zip   The website: index.html, styles.css, script.js
├── index.html                 React prototype: entry page
├── package.json               React prototype: dependencies and scripts
├── tsconfig.json              React prototype: TypeScript settings
└── metadata.json              React prototype: app details
```

## Development

Unzip the website, then serve its folder:

```bash
unzip "smart zambia website.zip" -d website
cd website
python3 -m http.server 8080
```

Then open <http://localhost:8080>.
