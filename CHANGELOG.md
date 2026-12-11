# Changelog

All notable changes to **Stone Paper Design System** are documented in this file.

## [3.2.0] - 2026-12-11

### Finalized Release — Symmetric 3-Column Inset Paper Workbench

- **Layout Architecture**:
  - Upgraded to **Symmetric 3-Column Inset Paper** inside `#paperSheet` at `>= 1280px`: left parchment list column (`336px`, `--bg-list`), centered pure-white focus workspace (`1fr`, inner `max-width: 920px`), and full-height docked right parchment context inspector (`280px`, `--bg-list`), eliminating ultrawide right-side void.
  - Added compact laptop breakpoint (`1280px–1439px` → `304px / 256px`), `< 1280px` bottom inspector fold, and `< 960px` single-layer `master ↔ detail` mobile drill-down with desktop-hidden `← 返回` navigation.
- **Design Tokens (`tokens.css`)**:
  - Finalized Warm Stone Light (`#F1EFEA` / `#FAF9F6` / `#FFFFFF`) and Warm Espresso Dark (`#121110` / `#171614` / `#1B1A18`) 3-layer CSS custom properties with zero raw `#RRGGBB` in component CSS.
  - Included harmonized `--bar-*` chart tokens, `--skeleton-*` warm shimmer tokens, `linear()` `--ease-spring` with `@supports` fallback, and `interpolate-size: allow-keywords`.
- **Components & Interactive Workbench (`index.html`)**:
  - Replaced native `<select>` elements with the accessible `.stone-select` Stone Paper floating listbox component (semantic status dots, checkmark SVG, keyboard `↑/↓/Enter/Esc` navigation, outside click dismiss, and `appearance: base-select` progressive CSS support).
  - Delivered 8 complete, zero-dependency offline Master-Detail views across Content/Course Operations and AI Tool Consoles plus the interactive 6-section Design Spec portal.
- **Documentation (`README.md`, `DESIGN_SYSTEM.md`, `LICENSE`)**:
  - Added complete repository README, Chinese Design System spec (`v3.2`), ready-to-paste AI system prompt, and MIT license.
