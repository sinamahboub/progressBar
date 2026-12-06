# progressBar

A small static demo page that shows a CSS progress bar: a single
"HTML -> 80%" bar built with plain HTML and CSS. No JavaScript and
no build step.

## How to run

Open `index.html` in any browser. No server or install step is needed.

## How it works

- `index.html` — the page markup. The bar's label, fill percentage and
  colors are set with inline CSS custom properties (`--fill`,
  `--frontColor`, `--backColor`, `--borderColor`, `--nameColor`).
- `assets/css/style.css` — the bar styling (rounded track, fill width
  taken from `--fill`), Vazirmatn font.

## Customize

Copy the `#progress` block in `index.html` and change `--fill: 80%`
(and the label text) to show a different skill and percentage.
