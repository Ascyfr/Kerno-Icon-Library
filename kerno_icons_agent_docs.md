# Kerno Icons

<p align="center">
  <img src="./image.webp" alt="Kerno Icons - Icon Library Preview" width="100%">
</p>

<p align="center">
  <strong>265 icons. 20 categories. One cohesive visual language.</strong>
</p>

<p align="center">
  A handcrafted monochromatic SVG icon library built around precision, consistency, and thoughtful geometry.
  Designed on a 24 × 24 optical grid, inspired by Apple's continuous-curvature geometry and SF Symbols rendering philosophy.
</p>

<p align="center">
  <strong>265 Original Icons</strong> &nbsp;·&nbsp;
  <strong>20 Categories</strong> &nbsp;·&nbsp;
  <strong>3 Rendering Modes</strong> &nbsp;·&nbsp;
  <strong>Zero Dependencies</strong>
</p>

---

## Overview

**Kerno Icons** is a handcrafted SVG icon system featuring a complete browser-based library, interactive inspector, live customization tools, and instant export functionality.

Every icon follows a consistent visual language, combining carefully balanced proportions, intentional negative space, rounded contours, and clean geometry.

The library comes with three rendering modes, allowing the same icon collection to adapt to different interface styles without compromising visual consistency.

Everything runs inside a single `index.html` file. No frameworks, build tools, package installations, or external dependencies are required.

Browse the collection, customize individual icons, inspect their SVG source, and export production-ready assets directly from your browser.

## At a Glance

| Specification | Details |
|---|---|
| Total icons | **265** |
| Categories | **20** |
| Rendering modes | **3** |
| Solid variants | **181** |
| Handcrafted SF Style overrides | **60** |
| Optical grid | `24 × 24` |
| Default stroke width | `1.75px` |
| Adjustable stroke width | `1–2.5px` |
| Icon size | `16–128px` |
| Default color | `currentColor` |
| Dependencies | None |
| Build process | None |

## The Icon Collection

265 original icons, organized into 20 categories for easy discovery and integration.

| # | Category | Icon Count |
|---:|---|---:|
| 01 | General | 16 |
| 02 | Navigation | 13 |
| 03 | Interface | 17 |
| 04 | Arrows & Directions | 17 |
| 05 | Communication | 13 |
| 06 | Social | 11 |
| 07 | Media & Playback | 18 |
| 08 | Files & Folders | 14 |
| 09 | Devices & Hardware | 15 |
| 10 | System Controls | 14 |
| 11 | Security & Privacy | 11 |
| 12 | Editing & Creativity | 14 |
| 13 | Development | 14 |
| 14 | Cloud & Storage | 9 |
| 15 | Shopping & Payments | 11 |
| 16 | Weather & Nature | 12 |
| 17 | Time & Calendar | 11 |
| 18 | People & Profiles | 11 |
| 19 | Symbols & Indicators | 13 |
| 20 | Miscellaneous | 11 |
| | **Total** | **265** |

## Rendering Modes

Three distinct rendering modes, each designed for a different visual context.

### 01. SF Style - Hierarchical

<code>variant: 'hierarchical'</code>

A layered rendering system inspired by Apple's SF Symbols hierarchical presentation.

Uses translucent secondary fills beneath crisp primary strokes and glyphs to introduce subtle visual depth without sacrificing clarity.

- 60 handcrafted hierarchical overrides.
- Automatic hierarchical synthesis for the remaining icons.
- Secondary fill opacity between `0.24–0.28`.
- Balanced primary and secondary visual layers.
- Default rendering mode.

Ideal for interface elements, navigation, feature cards, empty states, and modern application layouts.

### 02. Solid

<code>variant: 'solid'</code>

Bold, filled silhouettes designed for strong visual presence and high-contrast interfaces.

- 181 solid variants.
- Uses `fill-rule="evenodd"` for internal cutouts.
- Clear silhouettes and recognizable shapes.
- Falls back to Outline when an icon has no solid variant.

Ideal for active navigation states, selected controls, compact badges, and prominent interface actions.

### 03. Outline

<code>variant: 'outline'</code>

A minimal rendering style built around consistent rounded strokes and carefully balanced geometry.

- Uniform stroke styling.
- Rounded line caps and joins.
- Consistent visual weight.
- Continuous-curvature-inspired contours.
- Designed for clean, unobtrusive interfaces.

Ideal for toolbars, menus, navigation controls, dense layouts, and inline actions.

## Customization Studio

The built-in inspector gives you detailed control over the appearance of every icon.

### Custom Color

Choose any valid hexadecimal color globally through Display settings or customize individual icons directly inside the inspector.

Exported SVGs automatically apply your selected color.

At the default setting, icons preserve `currentColor`, allowing them to inherit their color from surrounding CSS.

### Stroke Control

A global toggle lets you enable or disable strokes instantly.

When strokes are disabled:

- The stroke-width slider becomes unavailable.
- Strokes are removed from exported SVG/HTML markup.
- Icons can be displayed in a clean fill-only style.

### Optical Grid

Enable the 24 × 24 keyline grid to inspect proportions, alignment, and positioning.

Useful for checking icon geometry and maintaining visual consistency across the collection.

### Preview Surfaces

Switch between dark and light preview surfaces to evaluate icon contrast in different interface environments.

### Size & Stroke Weight

| Control | Available Range |
|---|---|
| Icon size | `16–128px` |
| Stroke width | `1–2.5px` |
| Optical grid | `24 × 24` |
| Custom color | Any valid hex color |
| Preview surfaces | Light / Dark |

## Built-in Inspector

Click any icon to open its interactive inspector.

Explore the selected icon at different sizes, switch between rendering modes, preview it against light and dark backgrounds, and inspect its underlying SVG source.

The inspector also provides an integrated export workflow.

| Feature | Description |
|---|---|
| Copy SVG | Copy complete SVG markup to the clipboard. |
| Download SVG | Download the selected icon as an SVG file. |
| Copy HTML | Copy ready-to-use HTML markup. |
| Copy Name | Copy the icon's identifier. |
| SVG Source | Expand and inspect the underlying SVG source. |

Everything is accessible directly from the browser without additional tools.

## Keyboard Shortcuts

Kerno is designed with keyboard-first navigation in mind.

| Shortcut | Action |
|---|---|
| `/` | Focus icon search |
| `Ctrl + K` | Open search |
| `⌘ + K` | Open search on macOS |
| `←` | Navigate to previous icon |
| `→` | Navigate to next icon |
| `Esc` | Close inspector |

## Getting Started

No installation, dependencies, or build process required.

**01. Open the library**

Open `index.html` directly in any modern browser.

**02. Find an icon**

Search using an icon name, category, or keyword.

Examples:

- `lock`
- `wifi`
- `calendar`
- `code`
- `message`
- `camera`

**03. Customize**

Choose your preferred rendering mode:

- SF Style
- Solid
- Outline

Adjust the size, stroke width, color, and preview surface.

**04. Export**

Open any icon in the inspector and use the available export options to copy or download its SVG.

Your icon is ready to integrate into your project.

## Usage

### HTML / Inline SVG

Kerno exports standard SVG markup that can be embedded directly into HTML.

**Outline**

```html
<svg
  width="24"
  height="24"
  viewBox="0 0 24 24"
  fill="none"
  stroke="currentColor"
  stroke-width="1.75"
  stroke-linecap="round"
  stroke-linejoin="round"
  aria-hidden="true"
>
  <!-- Paste exported icon paths here -->
</svg>
```

**Solid**

```html
<svg
  width="24"
  height="24"
  viewBox="0 0 24 24"
  fill="currentColor"
  aria-hidden="true"
>
  <!-- Paste exported icon paths here -->
</svg>
```

**SF Style - Hierarchical**

```html
<svg
  width="24"
  height="24"
  viewBox="0 0 24 24"
  fill="none"
  aria-hidden="true"
>
  <!-- Paste exported hierarchical layers here -->
</svg>
```

These snippets illustrate the basic rendering structure. For actual usage, copy the complete SVG markup generated by the Kerno inspector.

### React / JSX

When embedding exported SVG markup into React or JSX, convert SVG attributes to their camelCase equivalents.

| SVG Attribute | React / JSX Attribute |
|---|---|
| `fill-rule` | `fillRule` |
| `fill-opacity` | `fillOpacity` |
| `stroke-width` | `strokeWidth` |
| `stroke-linecap` | `strokeLinecap` |
| `stroke-linejoin` | `strokeLinejoin` |
| `stroke-opacity` | `strokeOpacity` |

**Accessibility**

Keep `aria-hidden="true"` on decorative icons.

For standalone icon buttons, provide an accessible `aria-label` on the button element.

## AI Agent Integration

Kerno includes dedicated documentation for AI coding agents, autonomous development workflows, and programmatic SVG integration.

### Official Integration Reference

**[Read the Complete Kerno Icons AI Agent Documentation →](https://github.com/Ascyfr/Kerno-Icon-Library/blob/main/kerno_icons_agent_docs.md)**

The documentation contains:

- The complete, verified catalog of all 265 icon IDs.
- All 20 categories and their corresponding identifiers.
- Solid variant availability for individual icons.
- Handcrafted and automatically synthesized SF Style information.
- Rendering modes and implementation rules.
- Programmatic JavaScript API documentation.
- SVG rendering and export instructions.
- Color customization and stroke handling.
- React / JSX integration guidance.
- Practical implementation examples.

### JavaScript API

The integration reference documents the following functions:

| Function | Purpose |
|---|---|
| `renderSvg` | Render an icon as SVG markup. |
| `buildExportSvg` | Generate export-ready SVG markup. |
| `applyExportColor` | Apply a custom color to exported SVG. |
| `applyStrokeToggle` | Apply stroke visibility settings. |

### Example

```js
const icon = ICON_MAP['bell'];

const svg = renderSvg(icon, {
  size: 24,
  strokeWidth: 1.75,
  variant: 'hierarchical',
  showStrokes: true,
  className: 'nav-icon',
  ariaHidden: true
});
```

For complete function signatures, parameters, implementation details, and the full verified icon catalog, refer to the [official AI Agent Integration Guide](https://github.com/Ascyfr/Kerno-Icon-Library/blob/main/kerno_icons_agent_docs.md).

## Project Structure

```text
Kerno-Icon-Library/
│
├── index.html
│   └── Complete icon library browser,
│       inspector, customization studio,
│       and SVG exporter
│
├── kerno_icons_agent_docs.md
│   └── Complete icon catalog and
│       AI agent integration reference
│
├── README.md
│   └── Project overview and documentation
│
└── image.webp
    └── README preview and
        Open Graph banner
```

## Design Philosophy

Kerno is built around a straightforward principle:

**An icon should feel like a natural extension of the interface it belongs to.**

Every detail matters. Geometry, proportions, negative space, optical alignment, and stroke consistency all contribute to a cohesive visual system.

Rather than treating icons as isolated illustrations, Kerno approaches them as components of a shared design language.

The result is a collection designed to feel consistent across different interfaces, screen sizes, and visual environments.

No unnecessary complexity. No inconsistent visual language. Just carefully crafted icons.

---

<p align="center">
  <strong>Kerno Icons</strong>
  <br>
  A little more thought in every detail.
  <br><br>
  <a href="https://github.com/Ascyfr/Kerno-Icon-Library">GitHub Repository</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Ascyfr/Kerno-Icon-Library/blob/main/kerno_icons_agent_docs.md">AI Agent Documentation</a>
</p>
