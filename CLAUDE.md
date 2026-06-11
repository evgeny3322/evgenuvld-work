# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page bilingual (RU/EN) portfolio site. Pure HTML + CSS + vanilla JS — **no build step, no dependencies, no package manager**. The entire site is three files under `public/`.

## Running locally

Open `public/index.html` directly in a browser, or serve it so absolute-style paths match production:

```bash
cd public && python -m http.server 8080   # then open http://localhost:8080
# or: npx serve public
```

There are no tests, no lint, and no build. "Deploying" = publishing the contents of `public/` as-is.

## Architecture

Everything lives in `public/`:
- `index.html` — the page skeleton (nav, hero, about, services, projects, trust, process, contact, modal). Sections contain placeholder RU text that JS overwrites at runtime.
- `assets/js/script.js` — all behavior and most content (see below).
- `assets/css/styles.css` — all styling.

`script.js` is the heart of the project and holds the **data**, not just logic:

- **`I18N`** — the full RU/EN translation dictionary. Every translatable element in `index.html` carries a `data-i18n="key"` attribute; `applyLang(lang)` walks them and sets `innerHTML` from the dictionary. Values may contain HTML (e.g. `hero.name`), so they are injected as `innerHTML`, not `textContent`. To add/change visible copy, edit both the `ru` and `en` blocks of `I18N` — not the HTML.
- **`PROJECTS`** — the project case-study data, each field bilingual (`{ ru, en }`). Project cards and the detail modal are rendered entirely from this array. Add a project by appending an object here; `mockup` must be one of the supported types below, `wide: true` makes a card span two columns.
- **`mockup(type, seed)`** — generates the monochrome SVG "screenshot" for each project. Supported `type` values: `browser`, `phone`, `dashboard`, `shop`, `components`. There are no image assets for projects — they are drawn procedurally (the `dashboard` type uses `seed` for deterministic random bar heights).

### Render/data flow
`applyLang(lang)` is the single entry point that (re)builds the page for a language: sets `<html lang>`, document title and meta description, swaps all `[data-i18n]` text, then calls `buildMarquee()` and `renderProjects()`, and re-fills the modal if open. Language is detected on load via `detectLang()` (localStorage key `portfolio-lang`, else browser language) and toggled by `#langToggle`. **Because project cards are regenerated on every language switch, their event listeners and `IntersectionObserver` registration are re-attached inside `renderProjects`, not at init.**

Other init-time wiring: scroll-reveal (`revealObserver` adds `is-in`), animated metric counters (`countObserver` → `animateCount`, driven by `data-count`/`data-suffix` on `.metric__num`), nav `is-scrolled` state, and a cursor glow / card mouse-tracking that only activate when `pointer: fine` (`pointerFine`).

## Conventions

- CSS uses BEM-style class names (`block__element--modifier`) and CSS custom properties; animation timing is staggered via inline `style="--d:N"`.
- Keep RU and EN dictionaries in sync — a missing key silently leaves the placeholder/other-language text.

## Repo note

The `README.md` describes deploy tooling (`deploy/nginx.conf.example`, `netlify.toml`, `vercel.json`) that is **not present** in the repo — only `public/`, `README.md`, and `.gitignore` are tracked. Treat that section as intended setup, not existing files. Note also that `.gitignore` excludes `.claude/`.
