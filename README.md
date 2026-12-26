# Contrast Craft

A local-first web tool to check **WCAG color contrast**, fix failing color pairs, explore accessible palettes, and copy CSS variables — no sign-up, no tracking, no network calls.

**Live site:** https://basak-works.github.io/contrast-craft/

## Why

Low-contrast text is one of the most common accessibility failures on the web. Contrast Craft makes the check instant and the fix one click, so designers and developers can ship readable interfaces without guesswork.

## Features

- **Instant ratio** — pick text/background colors (picker or hex) and see the WCAG 2.x contrast ratio with a live preview (headline, body, link, and small print).
- **AA / AAA badges** — pass/fail for normal and large text at both conformance levels.
- **Fix text to AA** — automatically blends the text color toward black or white (whichever is closer) until it reaches 4.5:1.
- **Random accessible pair** — generates a fresh pair that already passes AA, for design exploration.
- **Curated presets** — eight starting pairs that pass AA for normal text, each labeled with its ratio.
- **Copy CSS** — exports `--text` and `--background` custom properties, ready to paste.
- **Share links** — both colors are encoded in the URL hash (for example `#17202A-F7F5EF`), so a pair can be shared or bookmarked.
- **Saved pairs** — keep up to 12 pairs in `localStorage`; they never leave your browser.
- **Swap** — flip text and background in one click.

## How it works

Contrast uses the WCAG relative-luminance formula: each sRGB channel is linearized, weighted (`0.2126 R + 0.7152 G + 0.0722 B`), and the ratio is `(L1 + 0.05) / (L2 + 0.05)`. Thresholds: AA needs 4.5:1 for normal text and 3:1 for large text; AAA needs 7:1 and 4.5:1 respectively.

## Run locally

No build step and no dependencies — it is a single `index.html`.

```bash
git clone https://github.com/basak-works/contrast-craft.git
cd contrast-craft
# open index.html in a browser, or serve it:
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Tech

Vanilla HTML, CSS, and JavaScript in one file. Deployed with GitHub Pages from the `main` branch.

## Privacy

Everything runs client-side. Saved pairs live in your browser's `localStorage`; nothing is sent anywhere.

## Ideas for next steps

- Color-vision-deficiency simulation
- Gradient and image-background sampling
- Export to Tailwind / design-token formats

---

An original [Basak Works](https://github.com/basak-works) project.
