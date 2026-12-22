# Kerno Icons

A handcrafted monochromatic SVG icon library on a `24 × 24` optical grid with **265 original icons** across **20 categories**, inspired by Apple's continuous-curvature geometry and SF Symbols rendering modes.

Ships as a single zero-dependency HTML browser/inspector with live customization, instant export, and AI-agent-ready documentation.

---

## Highlights

- **265 icons across 20 categories** — General, Navigation, Interface, Arrows, Communication, Social, Media, Files, Devices, System, Security, Editing, Development, Cloud, Shopping, Weather, Time, People, Symbols, and Miscellaneous.
- **3 rendering modes** — Switch live between:
  - **SF Style (`hierarchical`)**: Two-layer depth with translucent secondary fills (`fill-opacity="0.24–0.28"`) beneath crisp primary strokes and glyphs (60 handcrafted overrides + automatic synthesis for the rest).
  - **Solid**: Filled silhouettes with `fill-rule="evenodd"` cutouts (**181 solid variants**).
  - **Outline**: Uniform rounded strokes with continuous-curvature squircles.
- **Custom color picker** — Set any hex color globally in Display settings or per icon in the inspector modal. Exports automatically embed your chosen color (or preserve `currentColor` at default).
- **Stroke on/off toggle** — Turn strokes off with a single switch for clean fill-only icons; automatically disables the stroke-width slider and strips strokes from exported SVG/HTML.
- **Live inspector & optical grid** — Toggle between dark and light preview surfaces, overlay the `24px` keyline grid, adjust size (`16–128px`) and stroke weight (`1–2.5px`), and browse with arrow keys.
- **Instant exports** — One-click **Copy SVG**, **Download SVG**, **Copy HTML**, **Copy Name**, and expandable **SVG Source** drawer.
- **Keyboard-first** — Press `/` or `⌘K` / `Ctrl+K` to search, `←` / `→` to step through icons in the inspector, and `Esc` to close.
- **Zero dependencies** — No build step, no npm packages, no external CDN fonts or scripts.

---

## Quick Start

1. Open `kerno-icons-clean.html` directly in any modern browser.
2. Search by name, category, or keyword (e.g. `lock`, `wifi`, `calendar`, `code`).
3. Pick your mode (**SF Style**, **Solid**, or **Outline**), adjust **Size**, **Stroke width**, **Show strokes**, and **Color**.
4. Click any icon to inspect, preview on light/dark surfaces, and copy or download the SVG.

---

## Usage Examples

### Inline HTML

```html
<!-- Outline -->
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
  <!-- paths from Kerno Inspector -->
</svg>

<!-- Solid -->
<svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
  <!-- paths from Kerno Inspector -->
</svg>

<!-- SF Style (Hierarchical) -->
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" aria-hidden="true">
  <!-- layered fill-opacity + primary paths from Kerno Inspector -->
</svg>
```

### React / JSX

When pasting an exported SVG into JSX, convert these attributes to camelCase:

- `fill-rule` → `fillRule`
- `fill-opacity` → `fillOpacity`
- `stroke-width` → `strokeWidth`
- `stroke-linecap` → `strokeLinecap`
- `stroke-linejoin` → `strokeLinejoin`
- `stroke-opacity` → `strokeOpacity`

Keep `aria-hidden="true"` on decorative icons and place `aria-label` on standalone icon buttons.

---

## AI Agent Documentation

See [KERNO\_ICONS\_AGENT\_DOCS.md](https://www.google.com/search?q=.%2FKERNO_ICONS_AGENT_DOCS.md) for the complete AI-agent integration reference, including the programmatic JS API (`renderSvg`, `buildExportSvg`, `applyExportColor`, `applyStrokeToggle`) and the full verified catalog of all 265 icon IDs.

---

## Repository Contents

| File | Description |
| --- | --- |
| `kerno-icons-clean.html` | Self-contained icon library browser, customizer, and SVG exporter |
| `KERNO_ICONS_AGENT_DOCS.md` | Full icon ID catalog and integration rules for AI coding agents |
| `README.md` | Project overview and usage guide |

---

## License

Add your preferred license (e.g. [MIT](https://www.google.com/search?q=LICENSE)).
