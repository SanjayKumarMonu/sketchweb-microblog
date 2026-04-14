# AGENTS.md

## Project Overview

SketchWeb Microblog is a static customization layer for a personal blog hosted on the Micro.blog platform (Tiny Theme). It consists of two files:

- `style.css` — Complete visual stylesheet (light/dark mode, design tokens, typography, layout, components)
- `head-block-complete.html` — HTML/CSS/JS snippet injected into the blog's `<head>` block (author line, read time, TOC, content cards, share bar, structured data, IndexNow SEO)

There are no build tools, package managers, or server-side dependencies.

## Cursor Cloud specific instructions

### Running locally

Serve the repository root with any static HTTP server. Python's built-in server works well:

```bash
python3 -m http.server 8080 --directory /workspace
```

The JavaScript in `head-block-complete.html` activates only on URLs matching `/YYYY/MM/...` (blog post pattern). To test the JS features locally, create a demo HTML file at a path like `/2026/04/demo-post.html` that includes both `style.css` and `head-block-complete.html`.

### Linting and testing

There are no automated lint/test/build commands in this repo. Validation is visual — open the files in a browser and inspect the rendered output. For CSS validation, use an online W3C validator or a browser DevTools audit. For HTML/JS, use the browser console for errors.

### Key caveats

- The JS is designed for Micro.blog's Tiny Theme DOM structure. It expects elements like `.e-content`, `.p-name`, `time`, and URL patterns like `/YYYY/MM/...`. A standalone HTML page must replicate this structure for the JS to activate.
- External CDN dependencies (Google Fonts, Font Awesome, Ahrefs Analytics) are loaded at runtime. No local install needed.
- `style.css` line 1362-1367 hides share bar / scroll dot / back-to-top with `display: none !important`. The JS in `head-block-complete.html` sets `hidden = false` on the share bar, but the CSS override wins. To see the floating UI locally, temporarily remove those CSS rules.
