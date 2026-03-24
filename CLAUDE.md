# CLAUDE.md

This file provides guidance for AI assistants working on the mao-seminar repository.

## Project Overview

This is a **static HTML website** for 真央ゼミ (Mao Seminar) at C&R University. It serves as practice material for the Git tutorial book "わかばちゃんと学ぶGit使い方入門" (Learning Git with Wakaba-chan). The site features fictional characters from that book series.

## Repository Structure

```
mao-seminar/
├── index.html       # Top page (hero message, news, navigation cards)
├── member.html      # Member profiles (Professor Mao, Elmas, Wakaba)
├── works.html       # Seminar activities and extracurricular links
├── css/
│   └── common.css   # Single shared stylesheet for all pages
├── images/
│   ├── header.jpg         # Site header background
│   ├── icon_mao.jpg       # Professor Mao profile icon
│   ├── icon_elmas.jpg     # Elmas (assistant) profile icon
│   ├── icon_wakaba.jpg    # Wakaba (student) profile icon
│   ├── nav_book.jpg       # Navigation card image
│   ├── nav_member.jpg     # Navigation card image
│   ├── nav_twitter.jpg    # Navigation card image
│   ├── nav_works.jpg      # Navigation card image
│   └── nav_works.psd      # Photoshop source file (design asset)
├── .gitignore       # Ignores .DS_Store and Thumbs.db
├── README.md        # Japanese project documentation
└── CLAUDE.md        # This file
```

## Tech Stack

- **Pure HTML5 + CSS3** — no JavaScript frameworks, no build tools, no package managers
- **Google Fonts** — Montserrat loaded via CDN for headings
- **No backend** — fully static, no server-side code or database
- **No build pipeline** — no npm, webpack, or any compilation step

## Development Workflow

Since this is a static site with no build tools:

- **Editing**: Directly modify `.html` and `.css` files
- **Previewing**: Open HTML files directly in a browser, or use any static file server (e.g., `python3 -m http.server`)
- **No tests, no linting** — there are no automated checks to run before committing

## HTML Conventions

- All pages use `lang="ja"` (Japanese content throughout)
- Consistent page structure: `<header>` → `<main>` → `<footer>`
- Navigation is identical across all pages (TOP / MEMBER / WORKS links)
- External links use `target="_blank"`
- All pages reference `css/common.css` as the sole stylesheet
- Images always include descriptive `alt` attributes

## CSS Conventions (`css/common.css`)

- Charset declaration at top: `@charset "UTF-8";`
- **Grid system**: `.row` container with `.col` children using float-based layout
  - `.harf` class = 48% width (note: intentional misspelling of "half" — do not rename)
  - `.quarter` class = 22% width
- **Responsive breakpoint**: `max-width: 599px` switches columns to `display: block`
- **Color palette**:
  - Primary/links: `#2c9795` (teal)
  - Button: `#f90` (orange) background, white text
  - Footer background: `#01183d` (dark blue)
  - Footer text: `#4c6ea4`
- **Max content width**: 930px, centered with `margin: 0 auto`
- CSS sections are organized top-to-bottom: reset → header → main → footer → grid → tables → forms

## Key Decisions & Notes

- The `.harf` class name is a misspelling of "half" that has been preserved intentionally — do not rename it as it is used in multiple HTML files
- The `.psd` Photoshop source file is tracked in git; this is intentional for the Git tutorial context
- All commit messages in this repo are written in Japanese to match the tutorial book style
- The site has no JavaScript — avoid adding JS unless explicitly requested

## Git Conventions

- Commit messages are written in **Japanese**
- Commits follow a simple, descriptive style (e.g., `スタイルを追加`, `メンバー紹介ページを追加`)
- The default branch is `master`
