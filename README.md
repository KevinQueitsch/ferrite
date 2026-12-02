<p align="center">
  <img src="./assets/banner.svg" alt="Ferrite Color Scheme Banner" width="100%">
</p>

<h1 align="center">Ferrite</h1>

<p align="center">
  <strong>A calm, low-glare color specification for plain text and native Markdown.</strong><br>
  Designed for long reading and writing sessions across dark, mixed, and bright workspaces.<br>
  Zero neon. Zero violet. Zero external dependencies.
</p>

<p align="center">
  <a href="#preview">Preview</a> ·
  <a href="#color-specification">Color Specification (HEX &amp; RGB)</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#design-principles">Design Principles</a> ·
  <a href="#license">License</a>
</p>

---

## Preview

### Ferrite Dark — *Graphite & Amber*
Balanced matte graphite (`#242629`) paired with warm amber and muted earth metals. Built as an everyday all-rounder for dim rooms, mixed ambient lighting, and standard offices.

<p align="center">
  <img src="./assets/preview-dark.svg" alt="Ferrite Dark Editor Preview" width="100%">
</p>

### Ferrite Light — *Warm Stone & Ochre*
Soft, glare-free paper surface (`#E8E5DE`) with deep amber, rust copper, and olive accents. Built for direct daylight and brightly lit workspaces without harsh pure-white backgrounds.

<p align="center">
  <img src="./assets/preview-light.svg" alt="Ferrite Light Editor Preview" width="100%">
</p>

---

## Color Specification

<p align="center">
  <img src="./assets/palette-overview.svg" alt="Ferrite Core Palette Overview" width="100%">
</p>

Every color in **Ferrite** is documented in both **HEX** and **RGB** so the design can be ported to any editor, terminal, or toolset—today or twenty years from now. Contrast ratios are measured against each variant's editor canvas according to WCAG 2.1.

### Ferrite Dark (`Graphite & Amber`)

| Swatch | Element | Tone | HEX | RGB | Contrast | Role |
|:---:|---|---|---|---|:---:|---|
| <img src="./assets/swatches/242629.svg" width="18" height="18" alt="#242629"> | **Editor Background** | Matte Graphite | `#242629` | `rgb(36, 38, 41)` | Surface | Neutral, glare-free canvas |
| <img src="./assets/swatches/1e2023.svg" width="18" height="18" alt="#1E2023"> | **Sidebar & Tabs** | Deep Graphite | `#1E2023` | `rgb(30, 32, 35)` | Surface | Subtle structural separation |
| <img src="./assets/swatches/1a1c1f.svg" width="18" height="18" alt="#1A1C1F"> | **Title & Status Bar** | Charcoal Slate | `#1A1C1F` | `rgb(26, 28, 31)` | Surface | Outer window frame |
| <img src="./assets/swatches/2c2f34.svg" width="18" height="18" alt="#2C2F34"> | **Active Line** | Elevated Grey | `#2C2F34` | `rgb(44, 47, 52)` | Surface | Gentle cursor row highlight |
| <img src="./assets/swatches/423c2f.svg" width="18" height="18" alt="#423C2F"> | **Selection** | Dark Ochre | `#423C2F` | `rgb(66, 60, 47)` | Surface | Highlighted text background |
| <img src="./assets/swatches/d8d4ca.svg" width="18" height="18" alt="#D8D4CA"> | **Default Text** | Warm Bone | `#D8D4CA` | `rgb(216, 212, 202)` | 10.3:1 | Primary body text, low eye strain |
| <img src="./assets/swatches/e6a832.svg" width="18" height="18" alt="#E6A832"> | **Headings (`#`)** | Amber | `#E6A832` | `rgb(230, 168, 50)` | 7.2:1 | Clear structural anchors |
| <img src="./assets/swatches/e58852.svg" width="18" height="18" alt="#E58852"> | **Bold (`**...**`)** | Warm Copper | `#E58852` | `rgb(229, 136, 82)` | 5.8:1 | Emphasis, flags, key terms |
| <img src="./assets/swatches/b8b2a6.svg" width="18" height="18" alt="#B8B2A6"> | **Italic (`*...*`)** | Warm Ash | `#B8B2A6` | `rgb(184, 178, 166)` | 7.2:1 | Metadata, dates, secondary notes |
| <img src="./assets/swatches/cdbe7a.svg" width="18" height="18" alt="#CDBE7A"> | **Code & Inline (`` ` ``)** | Sand Gold | `#CDBE7A` | `rgb(205, 190, 122)` | 8.1:1 | Identifiers, values, code blocks |
| <img src="./assets/swatches/92aa86.svg" width="18" height="18" alt="#92AA86"> | **Blockquotes (`>`)** | Muted Sage | `#92AA86` | `rgb(146, 170, 134)` | 6.0:1 | Callouts, principles, notes |
| <img src="./assets/swatches/7fa3b8.svg" width="18" height="18" alt="#7FA3B8"> | **Links (`[...](...)`)** | Matte Steel | `#7FA3B8` | `rgb(127, 163, 184)` | 5.7:1 | References and paths |
| <img src="./assets/swatches/8a9099.svg" width="18" height="18" alt="#8A9099"> | **Lists & Rules (`-`, `---`)** | Slate Grey | `#8A9099` | `rgb(138, 144, 153)` | 4.7:1 | Quiet structural markers |
| <img src="./assets/swatches/7a7f87.svg" width="18" height="18" alt="#7A7F87"> | **Strikethrough (`~~...~~`)** | Muted Slate | `#7A7F87` | `rgb(122, 127, 135)` | 3.8:1 | Completed or superseded items |

### Ferrite Light (`Warm Stone & Ochre`)

| Swatch | Element | Tone | HEX | RGB | Contrast | Role |
|:---:|---|---|---|---|:---:|---|
| <img src="./assets/swatches/e8e5de.svg" width="18" height="18" alt="#E8E5DE"> | **Editor Background** | Warm Paper | `#E8E5DE` | `rgb(232, 229, 222)` | Surface | Neutral, glare-free canvas |
| <img src="./assets/swatches/dfdcd4.svg" width="18" height="18" alt="#DFDCD4"> | **Sidebar & Tabs** | Warm Stone | `#DFDCD4` | `rgb(223, 220, 212)` | Surface | Subtle structural separation |
| <img src="./assets/swatches/d6d2c9.svg" width="18" height="18" alt="#D6D2C9"> | **Title & Status Bar** | Muted Stone | `#D6D2C9` | `rgb(214, 210, 201)` | Surface | Outer window frame |
| <img src="./assets/swatches/ddd9d0.svg" width="18" height="18" alt="#DDD9D0"> | **Active Line** | Soft Sand | `#DDD9D0` | `rgb(221, 217, 208)` | Surface | Gentle cursor row highlight |
| <img src="./assets/swatches/d9cca8.svg" width="18" height="18" alt="#D9CCA8"> | **Selection** | Warm Linen | `#D9CCA8` | `rgb(217, 204, 168)` | Surface | Highlighted text background |
| <img src="./assets/swatches/26282b.svg" width="18" height="18" alt="#26282B"> | **Default Text** | Deep Charcoal | `#26282B` | `rgb(38, 40, 43)` | 11.7:1 | Primary body text, low eye strain |
| <img src="./assets/swatches/9a5600.svg" width="18" height="18" alt="#9A5600"> | **Headings (`#`)** | Deep Amber | `#9A5600` | `rgb(154, 86, 0)` | 4.5:1 | Clear structural anchors |
| <img src="./assets/swatches/ad431e.svg" width="18" height="18" alt="#AD431E"> | **Bold (`**...**`)** | Rust Copper | `#AD431E` | `rgb(173, 67, 30)` | 4.6:1 | Emphasis, flags, key terms |
| <img src="./assets/swatches/54524c.svg" width="18" height="18" alt="#54524C"> | **Italic (`*...*`)** | Dark Taupe | `#54524C` | `rgb(84, 82, 76)` | 6.2:1 | Metadata, dates, secondary notes |
| <img src="./assets/swatches/6e5a14.svg" width="18" height="18" alt="#6E5A14"> | **Code & Inline (`` ` ``)** | Deep Ochre | `#6E5A14` | `rgb(110, 90, 20)` | 5.3:1 | Identifiers, values, code blocks |
| <img src="./assets/swatches/3f5d3a.svg" width="18" height="18" alt="#3F5D3A"> | **Blockquotes (`>`)** | Deep Olive | `#3F5D3A` | `rgb(63, 93, 58)` | 5.9:1 | Callouts, principles, notes |
| <img src="./assets/swatches/2b5b75.svg" width="18" height="18" alt="#2B5B75"> | **Links (`[...](...)`)** | Deep Steel | `#2B5B75` | `rgb(43, 91, 117)` | 5.8:1 | References and paths |
| <img src="./assets/swatches/636870.svg" width="18" height="18" alt="#636870"> | **Lists & Rules (`-`, `---`)** | Slate Grey | `#636870` | `rgb(99, 104, 112)` | 4.5:1 | Quiet structural markers |
| <img src="./assets/swatches/85827a.svg" width="18" height="18" alt="#85827A"> | **Strikethrough (`~~...~~`)** | Faded Stone | `#85827A` | `rgb(133, 130, 122)` | 3.1:1 | Completed or superseded items |

---

## Installation

### Visual Studio Code (Native — 0 Extensions Required)

Ferrite runs directly on VS Code's built-in themes via `workbench.colorCustomizations` and `editor.tokenColorCustomizations`. No marketplace extension required.

1. Open Command Palette (`Ctrl+Shift+P` on Windows/Linux, `Cmd+Shift+P` on macOS).
2. Run **Preferences: Open User Settings (JSON)**.
3. Copy the contents of [`vscode-settings-dark.json`](./vscode-settings-dark.json) (or [`vscode-settings-light.json`](./vscode-settings-light.json)) into your `settings.json` and save.

### Sublime Text 4

1. Open Sublime Text and go to **Preferences → Browse Packages…**
2. Open the `User/` folder.
3. Copy [`Ferrite-Dark.sublime-color-scheme`](./Ferrite-Dark.sublime-color-scheme) and/or [`Ferrite-Light.sublime-color-scheme`](./Ferrite-Light.sublime-color-scheme) into `User/`.
4. Open Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) → **UI: Select Color Scheme** → choose **Ferrite Dark** or **Ferrite Light**.

---

## Design Principles

- **Plain-Text First:** Optimized for writing and reading raw Markdown directly in the editor—no preview panes or proprietary syntax needed.
- **No Extreme Luminance:** Avoids pure black (`#000000`, which causes halation and screen reflections) and pure white (`#FFFFFF`, which causes glare in dim lighting).
- **Restrained Chromatic Hierarchy:** Warm amber anchors headings, warm copper highlights bold emphasis, sand gold isolates inline code and code blocks, muted sage sets blockquotes apart, and completed/superseded items (`~~strikethrough~~`) recede naturally.
- **Editor-Agnostic & Future-Proof:** Pure JSON color definitions plus documented HEX and RGB values ensure zero vendor lock-in across Windows, macOS, and Linux.

---

## Repository Contents

```text
ferrite/
├── README.md                              # Visual specification (HEX, RGB & previews)
├── LICENSE                                # MIT License
├── vscode-settings-dark.json              # VS Code configuration (Ferrite Dark)
├── vscode-settings-light.json             # VS Code configuration (Ferrite Light)
├── Ferrite-Dark.sublime-color-scheme      # Sublime Text 4 scheme (Ferrite Dark)
├── Ferrite-Light.sublime-color-scheme     # Sublime Text 4 scheme (Ferrite Light)
└── assets/
    ├── banner.svg                         # Split dark/light header graphic
    ├── palette-overview.svg               # Visual core palette strip
    ├── preview-dark.svg                   # Editor mockup (Ferrite Dark)
    ├── preview-light.svg                  # Editor mockup (Ferrite Light)
    └── swatches/                          # Individual SVG color swatches for GitHub
```

---

## License

Released under the [MIT License](./LICENSE). Free to use, adapt, and share.
