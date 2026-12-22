# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Single-page static portfolio for Chiara Maria Dabusti, live at https://chiaradabusti.com. Plain HTML + Tailwind CSS v3; no framework, tests or linter.

## Commands

- `npm run watch`: rebuild CSS on change (unminified)
- `npm start`: serve `public/` on port 7777; run alongside `watch`
- `npm run build`: minified production CSS

## Architecture

- `public/` is the web root and is hand-edited: all markup lives in `public/index.html`. The exception is `public/style.css`, generated from `src/input.css`; make style changes in `src/input.css` or with Tailwind classes in the HTML.
- `public/style.css` is gitignored and CI builds it on deploy. On a fresh clone, run `npm run build` or `npm run watch` before serving, or the page is unstyled.
- Styling is split: page sections are styled by ID (`#firstblock` … `#sixthblock`) and custom classes in `src/input.css`, with Tailwind utilities inline in the HTML. Brand colors and fonts are in `tailwind.config.js`.
- Pushing to `master` deploys straight to production: `.github/workflows/deploy.yml` builds the CSS and publishes `public/` to GitHub Pages. The root `CNAME` is outside the published folder.

## Keep in sync

- **Title, description, job title**: repeated in `index.html` across the meta tags, Open Graph, Twitter card and JSON-LD.
- **Images**: the page uses `.webp`; most `.jpg`/`.png` files beside them are the originals. Each `<img>` sets `width`, `height`, `alt` and `loading`. The hero and the two CSS background images also have `<link rel="preload">` entries in the `<head>`, so update those when renaming.
- **Content changes**: update `<lastmod>` in `public/sitemap.xml`.
