# Paper & Sienna — design system for shaamzzkori.com

Extracted from the **live** site on 2026-11-22 (not from the repo's stale `refresh` branch):
`styles/main.css` 784 lines · `styles/header.css` 303 · `styles/pages.css` 782 · `styles/cv.css` 564.
Pages surveyed: `/`, `/en-US/` + `ru-RU/` × `index · about · cv · projects · contact · page`, `/404.html`.

| File | What it is |
|---|---|
| `DESIGN.md` | Spec in Google's [design.md](https://github.com/google-labs-code/design.md) format — tokens in YAML, rationale in prose. Lints clean (0 errors, 2 expected warnings). |
| `tokens.css` | Drop-in token module: every colour as a `light-dark()` pair, radii, spacing, shadows, fonts, easing. Copy of `main.css` lines 13–113 plus the pre-2024 fallback. |
| `styleguide.html` | Self-contained visual proof: palette pairs, type specimen, controls, cards, data patterns, chrome, do/don't. Opens offline, has a light/dark toggle. |

## Verify

```bash
# spec lint (0 errors expected)
npx -y -p @google/design.md designmd lint DESIGN.md

# contrast gate on token pairs (text ≥ 4.5:1)
python "$HOME/AppData/Local/hermes/skills/software-development/static-site-audit/scripts/contrast_check.py" --pairs pairs.txt

# open the visual guide
start styleguide.html
```

## The system in five lines

1. **One accent** — burnt sienna `#A9551F` / dark `#E2904F`. Nothing else is saturated except the 7px status dot.
2. **Three inks** — `--ink` (headings, values), `--ink-2` (body), `--ink-3` (uppercase labels). A fourth grey is a bug.
3. **Two families** — Playfair Display 500 for display only, Inter 400/500/600 for everything else; both need Cyrillic.
4. **Pill controls, paper cards** — radii are only 10 / 16 / 26 / 999; depth is `shadow-sm` → `shadow-md` on hover, never a hard drop shadow.
5. **Two themes, one token set** — all colours are `light-dark()` pairs; print forces `#fff`/`#000` and switches the CV sheet from grid to block.

## Using the tokens elsewhere

```html
<link rel="stylesheet" href="design-system/tokens.css">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Playfair+Display:wght@500;600&display=swap">
```

```css
body { background: var(--paper); color: var(--ink); font-family: var(--font-body); }
.card { background: var(--surface); border: 1px solid var(--line); border-radius: var(--r-md); box-shadow: var(--shadow-sm); }
```

Keep `color-scheme: light dark` reachable from `:root`; a manual switch only sets `data-theme="light|dark"`
(attribute absent = follow the OS), and the pre-paint inline script in `<head>` must restore
`localStorage['theme']` before the first paint.

## Maintenance

- Change the value in `styles/main.css` **first**, then mirror it in `tokens.css` and `DESIGN.md`. The live CSS is the source of truth; this folder is documentation.
- Add a token only if it is a colour, radius, shadow or font that at least two components share. Derived states (`--btn-hover`, `--bar-off`, `--header-bg`) are exactly the ones that break dark mode, so they belong in the token file, not inline.
- Print styles are part of the system: `@media print` must stay light even when the OS is dark.

## Known gaps (documented, not accidental)

- `--line-strong` hairlines are 1.6:1 (light) / 1.8:1 (dark) against paper — decorative. Use `#8C8378` (3.5:1) / `#6A6252` (3.1:1) if a 3:1 control boundary is required.
- `accent-line` is a 1px border colour, which design.md component properties cannot express — hence the two orphan-token warnings.
- **Un-tokenised control border.** `header.css .lang-switch` and `main.css .theme-toggle` hardcode `light-dark(#E6DFD4, #3B342C)`, which is *not* `--line` (`#E6DFD4` / `#2C2823`). Promote it to `--control-line: light-dark(#E6DFD4, #3B342C)` and reference it in both rules; until then, changing `--line` will not move those two borders.
- Root `/` is a language chooser with its own layout; it loads `main.css` + `pages.css` and no `header.css`, so any shared control must be styled in `main.css`.
