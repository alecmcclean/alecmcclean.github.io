# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## What this is

A personal academic website for Alec McClean, built with Jekyll and a fully
custom layout (the researcher theme has been removed entirely). Hosted on
GitHub Pages at alecmcclean.github.io.

## Local development

```bash
bundle exec jekyll serve
```

Serves at `http://localhost:4000`. Requires Ruby, Bundler, and the
`github-pages` gem (see `Gemfile`). Uses LibSass via `jekyll-sass-converter`
1.5.2 — `@use`/`@forward` are NOT supported; use `@import` only.

## Structure

- `index.md` — sole content page (hero, current work, news, background,
  papers, teaching, service)
- `_config.yml` — site metadata (title, URL, no theme key — fully custom)
- `_layouts/default.html` — single layout; contains all inline JS (ToC,
  news toggle, paper filters, BibTeX copy, dark mode toggle, fade-in
  animations)
- `_sass/vars.scss` — all design tokens (colors, fonts, sizes); edit here
  for visual changes
- `_sass/_style.scss` — all styles in one file; imports `vars`
- `_sass/typography.scss` — stub only (content absorbed into `_style.scss`)
- `_sass/tables.scss` — stub only (content absorbed into `_style.scss`)
- `css/main.scss` — Sass entry point (`@import "style"` only)
- `_data/news.yml` — news items in YAML, most-recent-first; the page
  renders these via Liquid
- `_data/papers.yml` — Selected papers, in display order; fields are
  documented at the top of the file
- `_data/paper_topics.yml` — topic filter ids and labels
- `_includes/papers.html` — renders the paper list and its filters
- `_includes/icon.html` — inline SVG icons for the hero links
- `files/` — PDFs (CV, slides) and profile photo (`am_pp.png`)

## Content conventions

- Page content lives in `index.md`; papers and news live in `_data/`. New
  top-level sections use `---`
  horizontal rules and `## Section Name` headings (kramdown auto-generates
  IDs for the floating ToC).
- Papers: add an entry to `_data/papers.yml`, with `***A. McClean***` for self.
  Abstracts are copied word for word from the paper; leave `abstract` out if
  the exact text is not at hand.
- Badge classes: `badge badge-published`, `badge-in-press`,
  `badge-under-review`, `badge-preprint`.
- News items live in `_data/news.yml` as `{date, text}` pairs. Text
  supports markdown (links, *emphasis*). Add new items at the top.
- Files referenced in `index.md` (slides, CV) must be placed in `files/`.
- Update the CV date note in the papers section header when a new CV is
  uploaded.

## Completed work

### Stage 1 — Fix profile photo
Root cause: missing `overflow: hidden` on `.profile-picture` container meant
`border-radius: 50%` didn't clip the image, and a global `img { width: 100% }`
rule from the old theme stretched the image inside the fixed-size box. Fix:
`overflow: hidden` + `object-fit: cover` + explicit `width/height: 100%` on
the `img`. Bumped display size from 85px → 150px.

### Stage 2 — Full visual overhaul + custom layout
Replaced the researcher theme entirely with a hand-written layout.
Key changes: sticky frosted-glass nav bar; raised white content card on a
warm gray chrome; floating fixed ToC sidebar (visible at ≥ 1100px viewport);
Inter (body) + Lora (headings) fonts loaded from Google Fonts; full
light/dark mode via `prefers-color-scheme`.

### Stage 4 — Data-driven news section
News items moved to `_data/news.yml`. Page renders them via a Liquid loop
with `markdownify`. Shows 5 most recent by default; a "Show older" button
(JS toggle) reveals the rest. Older items are hidden via `.news-older` CSS
class initially set to `display: none`.

### Stage 6 — Paper status badges
Coloured pill badges added to all 10 paper entries. Four variants with
matching dark-mode colours: Published (green), In Press (blue), Under Review
(orange), Preprint (gray).

### Ad hoc — March 2026 acceptances
"Comparing causal parameters" updated to accepted at *Biometrika*;
"Double cross-fit doubly robust" updated to accepted at *JRSSB*. Two
corresponding news items added at the top of `_data/news.yml`.

### Stage 7 — Polish
- **Smooth scroll**: `scroll-behavior: smooth` + `scroll-padding-top: 4.5rem`
  on `html` (already in place from Stage 2, verified).
- **Dark mode toggle**: sun/moon SVG button in nav. Writes `data-theme`
  attribute on `<html>` and persists choice in `localStorage`. FOUC
  prevention: tiny blocking `<script>` in `<head>` applies stored theme
  before first paint. SCSS uses `@mixin dark-theme` / `@mixin light-theme`
  consumed by both `@media (prefers-color-scheme: dark)` and
  `html[data-theme]` attribute selectors (attribute selector wins via
  higher specificity).
- **Fade-in animations**: `IntersectionObserver` on `.site-main h2` elements.
  Elements already in the viewport on load skip the animation. Off-screen
  sections fade in at `opacity 0→1` + `translateY(10px→0)` over 300ms.

### Stage 8 — Typography and spacing
- Body font size: 16.5px → **15.5px**
- Body line-height: 1.82 → **1.55**
- `h2`: 1.15rem → **1.4rem** (~21.7px); `h3`: 1rem → **1.15rem**
- Floating ToC font size: 0.76rem → **0.85rem** (~13.2px)
- `ul`/`ol`: added `line-height: 1.4`
- List item spacing (papers, teaching): margin 1rem → **0.6rem**,
  line-height **1.5**

### Ad hoc — December 2026 profile photo colour
The original `files/am_pp.png` was an iPhone HDR export (Display P3
primaries, PQ transfer) that browsers did not convert, so it looked gray and
washed out. It was tone-mapped to standard sRGB and resized to 400px tall,
with no HDR profile. Export any replacement photo as sRGB (SDR), not HDR.

### Ad hoc — December 2026 refresh
Hero with a one-sentence intro and icon links, a Current work (Ataraxis) section, and
news moved above the papers. Papers moved to `_data/papers.yml` with topic and
status filters and copyable BibTeX. New teal accent and Source Sans 3 /
Source Serif 4 fonts. The numbers in Stages 2 and 8 above are superseded by
"Design decisions" below. Deferred for later: an interactive causal inference
demo.

## Pending work

### Stage 3 — AI paper summaries (deferred)
Add a collapsible "Plain English Summary" toggle under each paper entry.
Summaries should be hard-coded (no runtime API calls). Each ~2–3 sentences:
problem, key idea, why it matters. Accessible to a smart non-statistician.
**Deferred because**: each summary needs careful human review before
publishing. Do not implement until summaries have been written and approved.

### Stage 5 — Blog scaffold (deferred)
Add a blog section with `_posts/`, a listing page, and nav link.
**Deferred because**: no posts are ready. Do not implement until at least
5 posts are ready to publish. Empty-state scaffold risks looking unfinished.

## Design decisions

### Layout
- **Card/panel**: content lives in a raised white card (`border-radius: 7px`,
  subtle `box-shadow`) on a cool gray chrome (`#EEF2F2`). Creates depth
  without heavy borders.
- **Content width**: 760px max. Deliberately narrower than many academic
  sites for better readability.
- **Floating ToC**: fixed-position sidebar, left of the card, only shown at
  ≥ 1160px viewport width. Positioned with `calc(50% - 380px - 1.5rem - 150px)`
  to maintain a constant gap from the card. Links shift colour on scroll
  (no opacity flash).
- **Profile photo**: 150px circle beside the hero text (110px, stacked above
  it on phones), `overflow: hidden` + `object-fit: cover`.

### Typography
- **Body**: Source Sans 3 (Google Fonts), 17px, line-height 1.5.
- **Headings**: Source Serif 4 (Google Fonts), weight 600. `h1` 2.1rem, `h2`
  1.4rem, `h3` 1.15rem.

### Colour palette
| Token | Light | Dark |
|---|---|---|
| Page chrome | `#EEF2F2` | `#0D1414` |
| Card bg | `#FFFFFF` | `#151E1E` |
| Body text | `#17201F` | `#DDE5E4` |
| Links | `#0B6B68` | `#6CC7BF` |
| Muted | `#5A6766` | — |

### Dark mode architecture
- OS preference via `@media (prefers-color-scheme: dark)`, scoped to
  `html:not([data-theme="light"])`. Keep that scope: without it, the base
  styles later in `_style.scss` override the dark colours.
- Manual override via `html[data-theme="dark"|"light"]` attribute (higher
  specificity than media query due to attribute selector).
- Both consume the same `@mixin dark-theme` / `@mixin light-theme` in SCSS.
- User choice persisted in `localStorage`; applied before first paint via
  blocking script in `<head>` to prevent FOUC.
- Toggle button: sun icon in dark mode, moon icon in light mode; sits at
  right edge of nav at `opacity: 0.55`, hover to `1`.

### Paper badges
Four status levels as coloured pills (`.badge` + modifier class):
- **Published** — green (`#dcfce7` / `#166534`)
- **In Press** — blue (`#dbeafe` / `#1e40af`)
- **Under Review** — orange (`#ffedd5` / `#9a3412`)
- **Preprint** — gray (`#e9eeee` / `#475453`)
Dark mode uses lower-opacity tinted backgrounds with lighter text.

### News section
- Source of truth: `_data/news.yml`, most-recent-first.
- Liquid renders items inline; markdown links/emphasis supported via
  `markdownify | remove: '<p>' | remove: '</p>' | strip`.
- First 5 shown; older items hidden with `.news-older { display: none }` and
  revealed by a plain-text "Show older" JS toggle.

### Sass architecture
- Single stylesheet: `_sass/_style.scss` imports only `vars.scss`.
- `typography.scss` and `tables.scss` are stubs kept to avoid broken
  `@import` errors from any cached references; they import nothing.
- Dark/light theme rules are in SCSS mixins at the top of `_style.scss`,
  used in three places: media query, `html[data-theme="dark"]`, and
  `html[data-theme="light"]`.

## Things to avoid

- Do not re-add the `theme: researcher` key to `_config.yml`.
- Do not use `@use` or `@forward` in Sass — LibSass does not support them.
- Do not add `nav:` entries to `_config.yml` without also updating the
  corresponding page/layout, as the nav is rendered from that list.
- Do not commit large unoptimised images to `files/` — profile photo should
  be ≤ 400px on its shortest dimension.
