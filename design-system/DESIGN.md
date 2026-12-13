---
version: alpha
name: "Paper & Sienna"
description: "Warm editorial portfolio: cream paper, ink-brown type, burnt sienna accent, Playfair Display headlines over Inter body, soft radii and quiet shadows."
colors:
  primary: "#1B1815"
  primary-dark: "#F2ECE3"
  paper: "#FBF8F3"
  paper-2: "#F4EFE7"
  surface: "#FFFFFF"
  ink: "#1B1815"
  ink-2: "#4C463F"
  ink-3: "#6B645B"
  line: "#E6DFD4"
  line-strong: "#CFC5B6"
  accent: "#A9551F"
  accent-strong: "#8A4416"
  accent-soft: "#F7EADF"
  accent-line: "#EED9C6"
  btn-hover: "#000000"
  btn-accent-fg: "#FFF9F4"
  bar-off: "#DBD2C4"
  online-dot: "#4E8B5C"
  photo-overlay: "#2B241C"
  photo-caption: "#FDF7EF"
  paper-dark: "#131110"
  paper-2-dark: "#1A1715"
  surface-dark: "#201C19"
  ink-dark: "#F2ECE3"
  ink-2-dark: "#C7BFB2"
  ink-3-dark: "#A9A296"
  line-dark: "#2C2823"
  line-strong-dark: "#453F37"
  accent-dark: "#E2904F"
  accent-strong-dark: "#F0A96C"
  accent-soft-dark: "#2B221B"
  accent-line-dark: "#47372A"
  btn-hover-dark: "#FFFDF9"
  btn-accent-fg-dark: "#1A1208"
  bar-off-dark: "#4F4739"
typography:
  display:
    fontFamily: Playfair Display
    fontSize: 3.75rem
    fontWeight: 500
    lineHeight: 1.04
    letterSpacing: "-0.015em"
  h1-page:
    fontFamily: Playfair Display
    fontSize: 3.4rem
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: "-0.015em"
  h2:
    fontFamily: Inter
    fontSize: 2.15rem
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  h3:
    fontFamily: Inter
    fontSize: 1.15rem
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  body:
    fontFamily: Inter
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: "0em"
  lede:
    fontFamily: Inter
    fontSize: 1.15rem
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "0em"
  eyebrow:
    fontFamily: Inter
    fontSize: 0.72rem
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.18em"
  label:
    fontFamily: Inter
    fontSize: 0.7rem
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.16em"
  button:
    fontFamily: Inter
    fontSize: 0.93rem
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "0.005em"
  chip:
    fontFamily: Inter
    fontSize: 0.8rem
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: "0.01em"
rounded:
  sm: 10px
  md: 16px
  lg: 26px
  pill: 999px
spacing:
  "2xs": 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  "2xl": 64px
  "3xl": 104px
  container: 1140px
  gutter: 40px
  header: 74px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.paper}"
    rounded: "{rounded.pill}"
    padding: 14px
    typography: "{typography.button}"
  button-primary-dark:
    backgroundColor: "{colors.primary-dark}"
    textColor: "{colors.paper-dark}"
    rounded: "{rounded.pill}"
    padding: 14px
    typography: "{typography.button}"
  button-primary-hover:
    backgroundColor: "{colors.btn-hover}"
    textColor: "{colors.paper}"
    rounded: "{rounded.pill}"
    padding: 14px
  button-primary-hover-dark:
    backgroundColor: "{colors.btn-hover-dark}"
    textColor: "{colors.paper-dark}"
    rounded: "{rounded.pill}"
    padding: 14px
  button-accent:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.btn-accent-fg}"
    rounded: "{rounded.pill}"
    padding: 14px
    typography: "{typography.button}"
  button-accent-dark:
    backgroundColor: "{colors.accent-dark}"
    textColor: "{colors.btn-accent-fg-dark}"
    rounded: "{rounded.pill}"
    padding: 14px
    typography: "{typography.button}"
  button-accent-hover:
    backgroundColor: "{colors.accent-strong}"
    textColor: "{colors.btn-accent-fg}"
    rounded: "{rounded.pill}"
    padding: 14px
  button-accent-hover-dark:
    backgroundColor: "{colors.accent-strong-dark}"
    textColor: "{colors.btn-accent-fg-dark}"
    rounded: "{rounded.pill}"
    padding: 14px
  button-ghost:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: 14px
    typography: "{typography.button}"
  button-ghost-dark:
    backgroundColor: "{colors.paper-dark}"
    textColor: "{colors.ink-dark}"
    rounded: "{rounded.pill}"
    padding: 14px
    typography: "{typography.button}"
  chip:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink-2}"
    rounded: "{rounded.pill}"
    padding: 5px
    typography: "{typography.chip}"
  chip-dark:
    backgroundColor: "{colors.paper-dark}"
    textColor: "{colors.ink-2-dark}"
    rounded: "{rounded.pill}"
    padding: 5px
    typography: "{typography.chip}"
  chip-accent:
    backgroundColor: "{colors.accent-soft}"
    textColor: "{colors.accent-strong}"
    rounded: "{rounded.pill}"
    padding: 5px
    typography: "{typography.chip}"
  chip-accent-dark:
    backgroundColor: "{colors.accent-soft-dark}"
    textColor: "{colors.accent-strong-dark}"
    rounded: "{rounded.pill}"
    padding: 5px
    typography: "{typography.chip}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: 30px
  card-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.ink-dark}"
    rounded: "{rounded.md}"
    padding: 30px
  project-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: 34px
  project-card-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.ink-dark}"
    rounded: "{rounded.md}"
    padding: 34px
  contact-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: 28px
  contact-card-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.ink-dark}"
    rounded: "{rounded.md}"
    padding: 28px
  cta-band:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: 40px
  cta-band-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.ink-dark}"
    rounded: "{rounded.lg}"
    padding: 40px
  site-header:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    height: 74px
  site-header-dark:
    backgroundColor: "{colors.paper-dark}"
    textColor: "{colors.ink-dark}"
    height: 74px
  site-footer:
    backgroundColor: "{colors.paper-2}"
    textColor: "{colors.ink-2}"
    padding: 64px
  site-footer-dark:
    backgroundColor: "{colors.paper-2-dark}"
    textColor: "{colors.ink-2-dark}"
    padding: 64px
  theme-toggle:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-2}"
    rounded: "{rounded.pill}"
    padding: 6px
    height: 36px
  theme-toggle-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.ink-2-dark}"
    rounded: "{rounded.pill}"
    padding: 6px
    height: 36px
  lang-switch-current:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    rounded: "{rounded.pill}"
    padding: 5px
  lang-switch-current-dark:
    backgroundColor: "{colors.ink-dark}"
    textColor: "{colors.paper-dark}"
    rounded: "{rounded.pill}"
    padding: 5px
  facts-row:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    padding: 17px
  facts-row-dark:
    backgroundColor: "{colors.paper-dark}"
    textColor: "{colors.ink-dark}"
    padding: 17px
  label:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink-3}"
    typography: "{typography.label}"
  label-dark:
    backgroundColor: "{colors.paper-dark}"
    textColor: "{colors.ink-3-dark}"
    typography: "{typography.label}"
  hairline:
    backgroundColor: "{colors.line}"
    height: 1px
  hairline-dark:
    backgroundColor: "{colors.line-dark}"
    height: 1px
  timeline-rail:
    backgroundColor: "{colors.line-strong}"
    width: 1px
  timeline-rail-dark:
    backgroundColor: "{colors.line-strong-dark}"
    width: 1px
  status-dot:
    backgroundColor: "{colors.online-dot}"
    rounded: "{rounded.pill}"
    size: 7px
  skill-bar-off:
    backgroundColor: "{colors.bar-off}"
    rounded: "{rounded.pill}"
    height: 3px
  skill-bar-off-dark:
    backgroundColor: "{colors.bar-off-dark}"
    rounded: "{rounded.pill}"
    height: 3px
  photo-caption:
    backgroundColor: "{colors.photo-overlay}"
    textColor: "{colors.photo-caption}"
    typography: "{typography.lede}"
---

## Overview

A personal portfolio for an IT support engineer that reads like a printed page, not a dashboard:
warm cream paper, ink-brown text, a single burnt-sienna accent, and an editorial serif reserved for
names, numbers and pull quotes. Everything else is one neutral sans (Inter). The system was designed
to survive two locales (EN/RU), a light and a dark theme, a printable A4 CV, and zero build step —
plain HTML, CSS, vanilla JS.

**Tone:** quiet, warm, precise. No gradients as decoration (only as very soft radial washes behind
hero/page heads), no glassmorphism, no coloured cards. Emphasis comes from typography scale, hairlines
and one accent at a time.

**Two non-negotiables**

1. The accent (`#A9551F` / dark `#E2904F`) is the *only* saturated colour in the UI. Status green
   (`#4E8B5C`) appears once, as a 7px "open to offers" dot.
2. Type colour is a three-step ink ramp — `ink` for headings and values, `ink-2` for body copy,
   `ink-3` for uppercase labels and captions. Never invent a fourth grey.

`primary` is an alias of `ink` kept for spec tooling; the CSS implementation calls it `--ink`.
Every `*-dark` token is the dark-theme counterpart of the same-named light token.

## Colors

All colour tokens are **pairs**: light value first, dark value second, implemented with
`light-dark(<light>, <dark>)` and switched by `color-scheme` (`:root[data-theme="light|dark"]`
overrides the system preference).

| Role | Light | Dark | Used for |
|---|---|---|---|
| `paper` | `#FBF8F3` | `#131110` | page background, chip fill |
| `paper-2` | `#F4EFE7` | `#1A1715` | alternating sections, footer, CV sidebar |
| `surface` | `#FFFFFF` | `#201C19` | cards, buttons, controls |
| `ink` | `#1B1815` | `#F2ECE3` | headings, strong text, primary button fill |
| `ink-2` | `#4C463F` | `#C7BFB2` | body copy, nav links |
| `ink-3` | `#6B645B` | `#A9A296` | eyebrows, labels, captions, metadata |
| `line` | `#E6DFD4` | `#2C2823` | hairlines, card borders |
| `line-strong` | `#CFC5B6` | `#453F37` | hover borders, timeline rail, ghost button outline |
| `accent` | `#A9551F` | `#E2904F` | links, index numerals, rules, focus ring, markers |
| `accent-strong` | `#8A4416` | `#F0A96C` | link/role text needing 4.5:1, button hover |
| `accent-soft` | `#F7EADF` | `#2B221B` | chip fill, icon disc, text selection |
| `accent-line` | `#EED9C6` | `#47372A` | accent chip border (1px border, not expressible as a component property) |

Measured WCAG ratios (light / dark): ink on paper 16.7 / 16.0 · ink-2 on paper 8.8 / 10.3 ·
ink-3 on paper 5.5 / 7.4 · accent on paper 4.95 / 7.5 · accent-strong on soft 6.1 / 7.9 ·
paper on ink (primary button) 16.7 / 16.0 · btn-accent-fg on accent 5.0 / 7.4.

Known gap: `line-strong` hairline is 1.6:1 (light) / 1.8:1 (dark) against paper. It is decorative
for cards and the timeline rail; for a strict 3:1 control boundary use `#8C8378` (3.5:1) light and
`#6A6252` (3.1:1) dark.

Photos over the shared background image sit under a fixed dark wash:
`linear-gradient(90deg, rgba(24,20,15,.72), rgba(24,20,15,.35) 55%, rgba(24,20,15,.1))` with
`#2B241C` as the base colour and `#FDF7EF` text (14.4:1).

## Typography

Two families, both with Cyrillic coverage — required, the site is bilingual.

- **Playfair Display 500** — display only: `h1`, the CV name, `404`/utility numerals, card indices,
  blockquotes, language-option codes. Never set paragraphs in it.
- **Inter 400/500/600** — everything else. `600` for headings, nav and button labels; `500` for
  chips, roles and links; `400` for body.

Scale is fluid: `clamp()` on every heading, fixed 16px body (15.5px under 560px). Display sizes above
are the desktop maximums. Line height tightens as size grows: 1.04 for display, 1.15 for h2/h3, 1.65
for body. Headings carry negative tracking (`-0.02em` … `-0.015em`); small uppercase labels carry
wide positive tracking (`0.1em`–`0.18em`).

The **eyebrow** is the signature label: 0.72rem, 600, uppercase, `0.18em` tracking, `ink-3`, preceded
by a 26×1px accent rule (`.eyebrow::before`). Every section starts with one. Body copy is `ink-2`,
never `ink` — that contrast is reserved for headings, values and `<strong>`.

## Layout

- Container: 1140px max, gutter `clamp(20px, 4.5vw, 40px)`, centred.
- Vertical rhythm: section padding `clamp(56px, 8vw, 104px)`, tight variant `clamp(40px, 5vw, 64px)`.
- Header is 74px tall, sticky, translucent (`rgba(251,248,243,.82)` light / `rgba(19,17,16,.82)` dark)
  with `backdrop-filter: saturate(180%) blur(14px)` and a 1px bottom hairline.
- Grids: hero `1.15fr / .85fr`, split `0.9fr / 1.1fr`, about `1.25fr / .75fr`, focus cards ×3,
  projects `0.85fr / 1.15fr`, contact `auto-fit minmax(240px, 1fr)`, footer `1.6fr / .9fr / 1.1fr`.
- Breakpoints: 1000px (hero/split/about collapse), 880px (header nav collapses), 820px (project card
  stacks), 620px (focus grid, facts stack), 560px (footer, body 15.5px).

## Elevation & Depth

Three shadows only, all warm-tinted in light mode and black in dark mode:

- `--shadow-sm` `0 1px 2px rgba(27,24,21,.05), 0 1px 1px rgba(27,24,21,.04)` — resting cards.
- `--shadow-md` `0 20px 45px -28px rgba(27,24,21,.45), 0 2px 8px rgba(27,24,21,.05)` — card hover,
  mobile nav panel, CV sheet.
- `--shadow-lg` `0 40px 80px -40px rgba(27,24,21,.55)` — hero portrait only.

Hover lift is part of the elevation language: cards `translateY(-3px)` + sm→md shadow, buttons
`-2px`, project cards `-2px`, all on `cubic-bezier(.2,.7,.3,1)` over 250–350ms. Depth is expressed as
"paper lifted off paper", never as a hard drop shadow.

## Shapes

- `--r-sm: 10px` — inner images, mobile controls.
- `--r-md: 16px` — cards, project cards, contact cards, CV sheet, notice blocks.
- `--r-lg: 26px` — hero portrait frame, CTA band.
- `--r-pill: 999px` — all buttons, chips, language switch, theme toggle, icon discs.
- Circles: brand monogram (38px, 52px large), CV photo (132px screen / 30mm print), status dot 7px,
  timeline markers 7–8px, list bullets 4–6px.

Borders are always 1px hairlines in `line` (rest) or `line-strong` (hover/rail). No 2px+ decorative
borders anywhere except the CV photo frame (3px surface) and the job marker ring (2px accent).

## Components

**Buttons** — pill, 0.93rem/500, `padding .85em 1.6em`, transparent 1px border kept on every variant
so sizes never shift. Primary = ink fill / paper label; hover inverts to black (light) or
`#FFFDF9` (dark) and lifts 2px with `shadow-md`. Accent = `accent` fill, `btn-accent-fg` label, hover
`accent-strong`. Ghost = transparent over the page background (recorded here as `paper` fill) with a
`line-strong` outline; hover fills `surface` and the border goes `ink`. Small = `.62em 1.15em`,
0.82rem (used inside project cards). Icons inside buttons are 1em stroke glyphs, `stroke-width: 1.8`.

**Chips** — pill, 0.8rem/500, `paper` fill + `line` border, `ink-2` label. Accent variant:
`accent-soft` fill, `accent-line` border, `accent-strong` label. Used for tech tags and CV skills;
inside the CV sidebar they switch to `surface` fill and allow wrapping.

**Cards** — `surface` fill, `line` border, `r-md`, `shadow-sm`, padding `clamp(22px, 2.5vw, 30px)`.
Optional `card__index` numeral (Playfair, accent, tabular) pinned to the top with
`margin-bottom: auto`, so the text baseline stays aligned across a 3-up row. Project cards are a
two-column split (media 2.06:1 that stacks to 16:9 at 820px) with `project-card__year` as a 0.75rem
uppercase tag. Contact cards are whole-card links: 38px accent-soft icon disc, `label` (0.72rem
uppercase), `value` (1rem/500), `note` pinned to the bottom in `ink-3`; hover turns only the value
accent.

**Facts list** — `dl.facts` with `dt` in the uppercase `ink-3` label style (9rem column) and `dd` in
`ink`; rows separated by hairlines, no outer vertical rules. This is the canonical "key → value"
pattern (about, contacts, home).

**Timeline / jobs** — a 1px `line-strong` rail with 7–8px accent dots. Timeline items pad
`0 0 1.6em 1.6em`; CV jobs use a ring marker (surface fill + 2px accent border) that fills accent when
`.job--current`.

**Header** — 38px ink circle monogram "DS" (rotates −6° and turns accent on brand hover), two-line
brand text (0.92rem name / 0.68rem uppercase role in `ink-3`), nav links 0.885rem/500 in `ink-2`
with a 1.5px accent underline that scales in from the left on hover and stays for
`aria-current="page"`. Right cluster: theme toggle (36px pill, 16px stroke icon, label hidden on
desktop) and language switch (3px inset pill, 34px min-width links, active pair = ink fill / paper
label).

**CV sheet** — 1060px two-column paper document: 300px `paper-2` sidebar (132px round photo, uppercase
section titles with a `line-strong` underline, skills, languages with 5-segment level bars of 3px
height, accent for "on" and `bar-off` for the rest) and a `surface` main column (Playfair name,
accent position, dot-separated meta line, `cv-section__title` with a rule running to the right edge).
Print is a different layout, not a shrunken screen copy: see below.

## Do's and Don'ts

**Do**

- Start every section with `.eyebrow` + `h2`; keep `.section-head` ≤46rem so the intro never runs wide.
- Use `accent-strong` for any accent-coloured text below 18px; reserve `accent` for rules, dots,
  numerals and the focus ring.
- Express hierarchy with scale, tracking and the ink ramp before reaching for colour or weight 700.
- Keep motion directional and short (14px rise for `.reveal`, 2–3px lift on hover), and always respect
  `prefers-reduced-motion` — the reveal baseline is `opacity: 0`, so a missing fallback hides content.
- Reuse the existing grid ratios and breakpoints instead of adding new ones.

**Don't**

- Don't add a second accent, coloured card backgrounds, or gradient buttons.
- Don't set body copy in `ink` or headings in `ink-2`; don't introduce a fourth grey.
- Don't use Playfair Display below 1.05rem or for running text.
- Don't use `border-radius` outside {10, 16, 26, pill} on containers, or square buttons — the pill is
  the brand's most recognisable shape.
- Don't let print inherit dark-theme tokens: `@media print` forces `#fff`/`#000` on the sheet and on
  every text block, hides chrome (header, footer, action bar, skip link) and converts the two-column
  CV sheet to `display: block`.
