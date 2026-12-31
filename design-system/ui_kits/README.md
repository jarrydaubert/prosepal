# ProsePal — Visual directions

The [selected exploration](prosepal/README.md) combines the literary notebook
and glass treatments. See the [visual guide](../readme.md) for how to use these
references alongside the SwiftUI app.

## The blend, in one rule

- **The writing is literary.** Serif prose on warm cream paper, faint ruled lines, a clay margin rule. Opaque, crisp, the hero — **never glass** (text must stay razor-sharp).
- **Everything that floats over it is glass.** Nav, dock, refine bar, tone chips, popovers, plan cards — warm-tinted frost, light edge, soft shadow.
- **Accent** is B's deeper ink-clay. **The wash** behind the glass is warm amber/cream with a whisper of sage — literary and calm, never the techy peach-pink of a generic glass UI.

`prosepal/index.html` contains the `.dir-prosepal` web theme and loads the four screen files.

---

## The exploration (archived for reference)

Five distinct visual directions for ProsePal, built on **one shared foundation** (`/styles.css` + the `.pp-*` components). Each direction is a theme — a small set of CSS-variable overrides on a `.dir-*` wrapper, plus a little direction-specific CSS — so the same components restyle automatically. Open each `index.html` to see five screens (welcome → workspace → draft → refine → upgrade) on a pannable rail.

| | Direction | Folder | The idea | Fed into the blend |
|---|---|---|---|---|
| **A** | Apple-native minimalist | `prosepal-minimalist/` | Maximum restraint; first-party Apple feel. | restraint, hairlines |
| **B** | Warm literary notebook | `prosepal-notebook/` | Cream paper, serif on ruled lines, margin notes. | **the writing soul** ★ |
| **C** | Premium glassy iOS 26 | `prosepal-glass/` | Translucent glass over a soft warm wash. | **the glass chrome** ★ |
| **D** | Calm private writing studio | `prosepal-studio/` | Dark-first focus mode. | — |
| **E** | Modern AI productivity, elegant | `prosepal-modern/` | Structured sections, ranked options. | — |

## How to read these

Each archived exploration folder is `{ index.html, screens.jsx }`; the decided `prosepal/` kit uses `{ index.html, screens-1.jsx ... screens-4.jsx, README.md }`. All kits share `../_shared/{frame.jsx, kit.css}` (the phone shell + page chrome). The screens are cosmetic recreations — buttons don't route — meant for **comparison and SwiftUI handoff**, not production logic.

## How web theming works

The kits share components and override tokens. Example (Direction B):

```css
.dir-notebook {
  --bg: oklch(0.957 0.018 80);      /* creamier paper      */
  --accent: oklch(0.520 0.110 40);  /* deeper ink-clay     */
  --canvas-font: var(--font-reading);
  --radius-card: 16px;
}
```
