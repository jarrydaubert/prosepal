---
name: prosepal-design
description: Use this skill for ProsePal visual exploration, prototypes and assets. Includes web components, typography, colours and comparative iPhone screen concepts.
user-invocable: true
---

# ProsePal Design System

Start with [the visual guide](readme.md) and [the product contract](../docs/PRODUCT.md).

Keep the writer’s words prominent. The selected exploration uses a warm paper
palette, clay accents, serif prose and a clear sans-serif interface.

## What's here
- **`styles.css`** — the single entry point. Link it and you get every token + the `.pp-*` component classes. (Tokens live in `tokens/`, component CSS in `components/*/*.css` via `components.css`.)
- **Components** (`window.ProsePalDesignSystem_019e02`) — React primitives in `components/{core,ios,writing,product}/`. Each has a `.d.ts` (props) and `.prompt.md` (usage). The writing-specific ones (WritingCanvas, DraftCard, ToneSelector, RefineBar, GenerationState) are the heart of the product.
- **Foundation cards** — `guidelines/*.card.html` (color, type, spacing, brand specimens).
- **Five visual directions** — `ui_kits/prosepal-{minimalist,notebook,glass,studio,modern}/`. Each is one foundation re-themed; see `ui_kits/README.md`.
- **Assets** — `assets/` (app icon, wordmark light/dark).

## How to use it
- **Visual artifacts** (slides, mocks, throwaway prototypes): copy the assets you need out of `assets/`, link `styles.css` (and Phosphor Icons + the Google fonts named in `tokens/fonts.css`), and build static HTML. The `ui_kits/_shared/frame.jsx` phone shell and any direction's `index.html` are good starting points — copy and adapt.
- **SwiftUI guidance**: start from the current app and approved scope. Use the
  kits for visual reference and check legibility, accessibility and interaction
  on the intended surface.

Treat trial offers, pricing, voice learning and privacy statements in examples
as illustrative. Verify claims against the actual feature and processing route.

## Font & icon substitutions
Web stand-ins for Apple faces include **Geist**, **Newsreader** and **Geist Mono**.
The web kits use **Phosphor** for SF Symbols. Check the native app for its actual fonts and icons.
