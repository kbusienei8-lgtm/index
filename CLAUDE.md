# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a single-page personal portfolio site for Kelvin, a UX/UI designer. The entire site lives in one self-contained file: `index (3).html` (note the space and parentheses in the filename — quote it in shell commands). There is no build system, package manager, linter, or test suite.

## Development

Preview changes by opening the file directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/index%20(3).html
```

## Architecture

Everything — markup, styles, and scripts — is inline in the single HTML file:

- **CSS** (`<style>` in `<head>`): organized into commented sections (NAV, HERO, SKILLS BAR, ABOUT, PROJECTS, EXPERIENCE TIMELINE, CONTACT, PROCESS, FOOTER, REVEAL, MOBILE). Design tokens are CSS custom properties on `:root` (e.g. `--accent`, `--ink`, `--border`) — change colors there, not inline. Fonts are Inter (body) and Playfair Display (headings) from Google Fonts. All mobile/responsive behavior is in the single `@media (max-width: 768px)` block at the end of the stylesheet.
- **Page sections** (`<body>`): nav → hero (with a CSS-built browser mockup) → scrolling skills bar → about → work/projects grid → design process → experience timeline → contact → footer. In-page navigation uses `#about`, `#work`, `#experience`, `#contact` anchors, so keep section `id`s in sync with nav and footer links.
- **JavaScript** (`<script>` before `</body>`): three behaviors — an IntersectionObserver that reveals `.reveal` sections on scroll, a scroll listener that highlights the active nav link, and the contact form handler.

## Contact form backend

The contact form POSTs to a Supabase REST endpoint (`/rest/v1/Message` table) using the publishable (client-safe) API key defined in the inline script's `SUPABASE_URL` / `SUPABASE_KEY` constants. On success it hides the form and shows the `#formSuccess` block. If you touch the form, keep the field names (`name`, `email`, `subject`, `message`) matching the Supabase `Message` table columns.
