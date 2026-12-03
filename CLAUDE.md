# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal portfolio site (Creative Digital Media Technologist), served by GitHub Pages at the custom domain in `CNAME` (`lhumbertoamz.com`). It is plain static HTML: there is no build step, package manager, linter or test suite. Pushing to `main` deploys.

To preview locally, open the `.html` files directly or serve the folder, e.g. `python -m http.server 8000`.

## Architecture

- **Five standalone pages**: `index.html` (hero + reel), `work.html` (project list, galleries, lightbox), `ia.html` (AI case study linked from work.html), `about.html`, `contact.html`. Each page is fully self-contained: CSS in one inline `<style>` block in the `<head>`, JS in one inline `<script>` at the end of `<body>`. There are no shared CSS/JS files.
- **Duplicated shared code**: The design tokens (`:root` CSS variables: `--bg`, `--accent: #C8FF00`, `--font-display` Syne / `--font-body` Inter / `--font-mono` Fragment Mono), the nav, the footer, the custom cursor (`#cursor` + `#cursorRing`, with `body { cursor: none }`), and the `.fade-up` → `.visible` IntersectionObserver are copy-pasted into every page. A change to any of them has to be made in each page by hand. Note that `ia.html` writes its `:root` block one property per line, while the other pages put several on one line.
- **Mobile menu**: Only `index.html` and `work.html` have the `#navMenu` / `#mobileMenu` / `#mobileClose` overlay. `about.html`, `contact.html` and `ia.html` do not.
- **Media**: Videos are Google Drive iframes (`https://drive.google.com/file/d/<id>/preview`), usually paired with a `/view` link for opening the file in a new tab. The only local assets are `adcademy-1..5.png`, used by the work.html carousel and lightbox.
- **work.html carousel/lightbox**: The JS hardcodes `itemWidth=382`, `totalItems=5`, and the `lightboxImages` array. Adding or removing gallery images means updating all three to match the markup. Project items set `data-category`, which the cursor label shows on hover.

## Conventions

- Site copy is in Spanish (`<html lang="es">`), with English nav labels (Work / About / Contact) and project names.
- Inline styles and CSS are written in compact one-line rules. Keep to the existing visual language: dark surfaces, the lime accent, outlined display text (`-webkit-text-stroke`), and uppercase mono labels.
