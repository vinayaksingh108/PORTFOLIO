# Vinayak Singh — Engineering notebook

My personal portfolio, built as a static website for GitHub Pages.

**[Visit the portfolio](https://vinayaksingh108.github.io/PORTFOLIO/)**

The site brings together selected software projects, my academic journey, technical interests and campus activities. Project illustrations are conceptual, not product screenshots.

## Run locally

No build step or package installation is required.

```sh
python3 -m http.server 8000
```

Open http://localhost:8000 in a browser.

## Structure

- `index.html` — page content, responsive CSS, original portrait, SVG illustrations and lightweight JavaScript.
- ORBIT: interactive technology map with eight selectable nodes, animated orbital tracers, and a local command console for navigating projects and skills.
- Filterable project gallery with categorized technology stacks and expandable project notes.
- Lightweight scroll progress, entry transitions, orbital motion and pointer-aware project artwork; reduced-motion preferences are respected.
- Contact form includes a message counter, visible delivery feedback and an optional copy-email action.
- Theme selection respects the device preference and can be changed manually.
- The contact form uses Formspree; direct email is available as a fallback.

## Updating the site

Edit the relevant section in `index.html`. Keep project descriptions factual, use real repository links and test the layout on mobile and desktop before publishing. Contact-form delivery depends on the configured Formspree account and should be verified separately.

Hosted on GitHub Pages.
