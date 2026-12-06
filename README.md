# Atharv | yeh mene hi bana hai

My personal homepage: a simple page of quick-launch buttons to the sites and projects I use most. It's a single HTML file, so there's nothing to install.

**Live site:** https://op90i.github.io/cookp/

> Educational use only. Made by Atharv, 2026.

## What's on the page

- **Essay Helper:** my essay-writing web app
- **GitHub Repo:** the source code for my projects
- **SAP Learning**
- **ChatGPT**
- **YouTube**
- **Prime Video**
- A few other favorite links

## Design

- Dark theme with animated gradient buttons
- Buttons grow slightly when you hover or tap them
- Centered layout that works on phones and desktops

## Tech

- HTML and CSS
- [Tailwind CSS](https://tailwindcss.com) loaded from the CDN
- No build step and no JavaScript

## Run locally

1. Download `index.html`.
2. Open it in any modern browser. An internet connection is needed for the Tailwind styles.

## Edit the links

Each button is one line in `index.html`:

```html
<a href="https://example.com" class="glow-btn ...">Button name</a>
```

Change the `href` for the address and the text for the label. Copy a line to add a new button.

## Deploy

This is hosted with GitHub Pages: **Settings → Pages → Deploy from a branch → main → / (root)**. The site updates 1-2 minutes after each commit.

## License

Free to use for learning and personal projects.
