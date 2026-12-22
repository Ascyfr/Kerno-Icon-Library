# Kerno Icons

<p align="center">
  <img src="./image.webp" alt="Kerno Icons Preview" width="100%">
</p>

<p align="center">
  <strong>One library. 265 handcrafted icons. Infinite ways to use them.</strong>
</p>

<p align="center">
  A monochromatic SVG icon system built for interfaces that value precision, consistency, and detail.
  Designed on a 24 × 24 optical grid, inspired by Apple's icon geometry and SF Symbols rendering philosophy.
</p>

<p align="center">
  <strong>265 Icons</strong> · <strong>20 Categories</strong> · <strong>3 Rendering Modes</strong> · <strong>Zero Dependencies</strong>
</p>

---

## Overview

**Kerno Icons** is a handcrafted SVG icon library with its own browser-based inspector, customization engine, and export workflow.

Every icon is designed around a consistent visual language: balanced proportions, carefully considered negative space, clean geometry, and smooth rounded contours.

The entire experience lives inside a single `index.html` file. No build tools, package installations, frameworks, or external dependencies are required.

Browse the collection, customize individual icons, inspect their SVG source, and export production-ready assets in seconds.

## The Collection

265 original icons organized into 20 carefully structured categories.

| Category | Coverage |
|---|---|
| General | Common interface elements and everyday actions |
| Navigation | Menus, directions, panels, and navigation controls |
| Interface | UI components, controls, and layout elements |
| Arrows | Directional indicators and movement |
| Communication | Messaging, calls, and conversations |
| Social | Social platforms and community interactions |
| Media | Audio, video, playback, and entertainment |
| Files | Documents, folders, and file operations |
| Devices | Computers, phones, and hardware |
| System | Settings, preferences, and system controls |
| Security | Privacy, protection, and authentication |
| Editing | Creation, adjustment, and formatting |
| Development | Code, terminals, and developer tools |
| Cloud | Storage, synchronization, and connectivity |
| Shopping | Commerce, payments, and purchases |
| Weather | Atmospheric conditions and forecasts |
| Time | Clocks, calendars, and scheduling |
| People | Profiles, users, and account elements |
| Symbols | Mathematical and general-purpose symbols |
| Miscellaneous | Additional utility and specialized icons |

## Rendering Modes

Three distinct rendering styles. One consistent design language.

### 01. SF Style

A hierarchical rendering system inspired by SF Symbols.

Uses layered visual depth through translucent secondary fills (`fill-opacity="0.24–0.28"`) beneath crisp primary strokes and glyphs.

- 60 handcrafted hierarchical overrides.
- Automatic synthesis for the remaining icons.
- Subtle depth without compromising legibility.

### 02. Solid

Bold, filled silhouettes designed for high-contrast interfaces.

- 181 handcrafted solid variants.
- `fill-rule="evenodd"` for internal cutouts.
- Clean, recognizable shapes.

### 03. Outline

A minimal outline treatment with consistent rounded strokes.

- Uniform stroke styling.
- Rounded caps and joins.
- Carefully balanced visual weight.
- Smooth, continuous-curvature-inspired contours.

## Customization Studio

The built-in inspector gives you control over how every icon looks and behaves.

**Color**

Choose any hexadecimal color globally through Display settings or customize individual icons directly inside the inspector. Exported SVGs automatically apply your selected color while preserving `currentColor` at the default setting.

**Stroke Control**

Toggle strokes on or off globally.

When disabled, the stroke-width control becomes unavailable and exported SVG/HTML automatically has its strokes removed.

**Optical Grid**

Overlay a 24 × 24 keyline grid to inspect icon proportions, alignment, and spacing.

**Preview Surfaces**

Switch between light and dark backgrounds to evaluate contrast and visibility.

**Size & Weight**

| Setting | Range |
|---|---|
| Icon size | 16–128 px |
| Stroke width | 1–2.5 px |
| Grid | 24 × 24 |
| Color | Any valid hex color |

## Built-in Inspector

Click any icon to open its detailed inspector.

Inspect the icon at different sizes, compare rendering modes, test light and dark surfaces, and examine its underlying SVG source.

Every icon comes with an instant export workflow:

- **Copy SVG** - Copy the complete SVG markup.
- **Download SVG** - Save the icon as an SVG file.
- **Copy HTML** - Copy ready-to-use HTML markup.
- **Copy Name** - Copy the icon's identifier.
- **SVG Source** - Expand and inspect the original SVG source.

No manual extraction or additional tooling required.

## Keyboard Shortcuts

Designed to work just as well without a mouse.

| Shortcut | Action |
|---|---|
| `/` | Focus icon search |
| `Ctrl + K` | Open search |
| `⌘ + K` | Open search on macOS |
| `←` | Previous icon in inspector |
| `→` | Next icon in inspector |
| `Esc` | Close inspector |

## Getting Started

No installation. No dependencies. No build process.

**1. Open the library**

Open `index.html` directly in any modern browser.

**2. Find an icon**

Search by name, category, or keyword. Try `lock`, `wifi`, `calendar`, or `code`.

**3. Customize**

Choose between SF Style, Solid, and Outline. Adjust the size, stroke weight, display color, and preview surface.

**4. Export**

Open an icon, inspect its source, and copy or download the SVG.

That's it. Your icon is ready to use.

## Usage

### HTML / Inline SVG

Copy the exported markup directly into your HTML.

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

**SF Style (Hierarchical)**

```html
<svg
  width="24"
  height="24"
  viewBox="0 0 24 24"
  fill="none"
  aria-hidden="true"
>
  <!-- Paste exported hierarchical icon layers here -->
</svg>
```

For accurate rendering, use the complete SVG markup generated by the Kerno inspector rather than mixing paths from different rendering modes.

### React / JSX

When embedding exported SVG markup into JSX, convert SVG attributes to their React-compatible camelCase equivalents.

| SVG attribute | JSX attribute |
|---|---|
| `fill-rule` | `fillRule` |
| `fill-opacity` | `fillOpacity` |
| `stroke-width` | `strokeWidth` |
| `stroke-linecap` | `strokeLinecap` |
| `stroke-linejoin` | `strokeLinejoin` |
| `stroke-opacity` | `strokeOpacity` |

Keep `aria-hidden="true"` on decorative icons. For icon-only interactive buttons, provide an accessible `aria-label` on the button.

## AI Agent Integration

Kerno includes dedicated documentation for AI coding agents and automated development workflows.

**[Read KERNO_ICONS_AGENT_DOCS.md](./KERNO_ICONS_AGENT_DOCS.md)**

The integration reference includes:

- The complete, verified catalog of all 265 icon IDs.
- Icon identification and selection rules.
- Programmatic JavaScript API documentation.
- SVG rendering and export instructions.
- Color customization and stroke handling.
- Implementation guidance for generated interfaces.

### Available JavaScript API

| Function | Purpose |
|---|---|
| `renderSvg` | Render an icon as SVG |
| `buildExportSvg` | Build export-ready SVG markup |
| `applyExportColor` | Apply the selected export color |
| `applyStrokeToggle` | Apply stroke visibility settings |

Refer to the agent documentation for the actual function signatures, parameters, and integration requirements.

## Project Structure

```text
kerno-icons/
│
├── index.html
│   └── Complete icon browser, inspector,
│       customization studio, and exporter
│
├── KERNO_ICONS_AGENT_DOCS.md
│   └── Full icon catalog and AI integration reference
│
├── README.md
│   └── Project overview and documentation
│
└── image.webp
    └── README preview and Open Graph banner
```

## Design Philosophy

Kerno is built around a simple principle: icons should feel like part of the interface, not decorations placed on top of it.

Consistent geometry, intentional spacing, optical balance, and restrained visual detail guide the entire collection.

No unnecessary complexity. No inconsistent visual language. Just carefully crafted icons that work together.

---

<p align="center">
  <strong>Kerno Icons</strong>
  <br>
  Crafted with precision. Built for interfaces.
</p>
