# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Personal academic homepage for Wonjun Choi, served as-is by GitHub Pages at https://wonjunchoi23.github.io/. There is no build step, package manager, linter or test suite. `.nojekyll` disables Jekyll, so files are served exactly as they sit in the repo and a file's path is its URL.

## Preview

```sh
python3 -m http.server 8000   # → http://localhost:8000
```

Opening `index.html` via `file://` also mostly works, but use the server so `content.js` and the images load the same way they do in production.

## Architecture

Two files make up the site:

- **`content.js`**: all page text, stored as `window.SITE` (about, news, publications, pubLegend, education, awards, plus `me`, the owner's name, and `people`, a map of co-author names to their homepages). Content edits (a new paper, a news item) belong here only.
- **`index.html`**: all styles (one `<style>` block, with palette and font-stack tokens as `:root` custom properties) and several inline `<script>` blocks:
  1. **Renderer**: reads `window.SITE` and injects HTML into fixed container ids (`aboutText`, `portrait`, `newsList`, `pubList`, `eduList`, `awardList`). A new `SITE` field shows up on the page only after the renderer is changed to output it. A list missing from `SITE` renders as an empty section instead of breaking the sections after it. News lists the newest `NEWS_SHOWN` (5) items and folds older ones into an "Earlier" `<details>`, but only once there are at least two to fold. The list never scrolls on its own.
  2. **Canvas + collapsing header**: a full-bleed `<canvas id="bg">` draws a drifting node graph with pulses travelling along edges. The same script also drives the hero header, which shrinks into a pinned top bar as you scroll (`paint(progress)`, `measureHeader()`). Pinned, the name (30px) sits at the left edge of the text column and the icon row at its right edge, on one line (about 60px tall). Where the two don't fit side by side (phones), both stay centred with the icons under the name (about 100px). `measureHeader()` decides which (`row`) and computes the offsets and the bar height itself, from `offset*` values, instead of reading the header's rendered height. The bar's backdrop (`.bar-bg`) is fully opaque so text scrolling under it never shows through the name. An elliptical "clearance" zone fades the graph out behind the header text and follows it as it collapses. `measureHeader()` depends on rendered text metrics, so it runs again once `document.fonts.ready` resolves. It also publishes the pinned bar's height as `--bar-h`, which `html { scroll-padding-top }` uses so anchor jumps and keyboard focus land below the bar. Resizes that only change the height by a small amount are ignored so the mobile URL bar doesn't make the header jump. A hidden tab cancels its pending animation frame (a flag alone would let the paused frame fire next to the restarted loop, adding a loop per tab switch), and pointer repulsion is switched off by `pointerout` without a `relatedTarget`, because `pointerleave` never reaches `window`.
  3. **Scroll reveal + dot-rail nav**: one `<script>` block with two IIFEs. The reveal one uses IntersectionObserver (see below) and is kept separate so an error in another script can't leave sections invisible. The dot rail lights the section at the centre of the viewport, the last section once the page is scrolled to the very bottom (on a tall screen it can't reach the centre), and a clicked dot or the Scroll hint until the reader's own next scroll, key press or click.
  4. GoatCounter analytics.

Content below the hero sits on an opaque `.sheet` column, so the graph only shows in the side gutters. Sections fade in through the `.reveal` class: opacity on the section, the 18px rise on its children, so the section's own box (what anchor jumps aim at) never shifts. A safety timeout, started once the tab is visible, forces them visible only if the observer never reports; print and `prefers-reduced-motion` always show them. The page respects `prefers-reduced-motion` and pauses the animation while the tab is hidden.

## Content conventions (content.js)

- Every text field (`html`, `title`, `authors`, `venue`, `award`, `what`, `meta`, ...) is raw HTML, so links go inline. External links use `target="_blank" rel="noreferrer"`. The renderer adds these to `url`/`orgUrl`/`links[].url` automatically when the value starts with `http`.
- In `authors`, the markers `*` (equal contribution), `†` (corresponding) and `‡` are superscripted automatically, every occurrence of `SITE.me` is bolded, and every name listed in `SITE.people` is linked to its homepage (in every publication).
- `award` on a publication (e.g. `'Best Paper Award!'`) adds an italic ☆ label after its links.
- `ongoing: true` on a publication (work under review) greys out the whole entry and moves it into the collapsed "Under review" `<details>` below the published papers. That block and News's "Earlier" block share the `.fold` class (a chevron marker that turns down when open).
- News and publications are listed newest first. News `date` is free text but keeps the `YYYY.MM` shape so the column lines up.
- Entries that are temporarily removed are kept as `/* ... */` comments rather than deleted.
- Awards are kept in `content.js` but not shown: `<section id="awards">` has the `hidden` attribute. To show them, remove `hidden` and also add an Awards link to the `#dotnav` list in `index.html`.

## Assets and design

- Fonts come from Google Fonts: Lato for body text, Source Serif 4 for paper titles, venues and the award label, and IBM Plex Mono for the Paper/Code/Poster links and dot-nav labels. In CSS, use the `--font-sans`, `--font-serif` and `--font-mono` tokens instead of repeating the stacks, and keep the Google Fonts URL to the weights actually used.
- The sage-green palette matches the DAIS Lab site. Small coloured text (venue, award label, author markers, the "Under review" label) uses `--accent-text`, a darker sage that passes 4.5:1 on the page background; `--accent` is for rules, dots and hover states. `--muted-light` is the lightest grey used for text and also passes 4.5:1. Body text is 16px (`.lead`), list rows about 15px, and the smallest labels 11.5–12px. Translucent tints use `rgba(var(--accent-rgb), a)` (and `--bg-rgb` the same way). The canvas has its own RGB constants (`NODE`, `ACC`) that are separate from the CSS variables.
- Paper titles, co-authors, venues, Paper/Code/Poster and the education links share one "quiet link" rule: no underline at rest, an accent rule on hover. Venue and Paper/Code/Poster override only the hover.
- Missing assets are tracked in `ASSETS.md` (in Korean); only the CV PDF is left (`files/cv.pdf`; until it exists the header's CV icon points at the placeholder `cv.html`). PDFs go in `files/` and images in `images/`.
- `images/og-image.png` (link previews) is a 1200×630 headless-Chrome capture of the hero with the scroll hint and scrollbar hidden. Re-capture it when the hero text or icons change.
- `todo.md` is a scratch note of content to add to the site later (reviewer experience, patent, teaching experience, ...). It is not rendered on the page. When asked to apply the todo, read it, add the entries to `content.js` (and extend the renderer/dotnav in `index.html` if a new section is needed), then remove the finished items from `todo.md`.
- `demo/` holds scratch design prototypes (font, nav, and layout experiments). It is gitignored and not part of the site.
- `CODEBASE.md` is a gitignored Korean write-up of this codebase for the owner. Keep it in sync when the architecture or content conventions change. `README.md` is intentionally minimal (one line plus the site link).
