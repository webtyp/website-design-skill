# webtyp Website Design Context (`widgetstyle` & Public Presence)

This file adapts `skills/gemini-frontend-design/SKILL.md` to the `webtyp` framework (`webtyp/css`, `webtyp/widgetstyle`, `webtyp/layout/landing`, `webtyp/components`, `webtyp/image`, `webtyp/publicsite`).

## 1. Typed Stylesheets Only — Zero Raw CSS
- Every visual rule in `webtyp` lives in `<pkg>/buildassets/css.go` returning `*css.Stylesheet` built with `widgetstyle.For(&Widget{})` (**widget-styling**).
- Never write raw CSS strings, `<style>` blocks, `style="..."` attributes, hardcoded hex codes, `px`, or `rem` in Go files.
- When a design rule requires a visual treatment `widgetstyle` cannot express yet (display typography `TextDisplay`, full-bleed `HorizonVeil`, `Glass` sticky nav, `HoverLift`, `HoverZoom`), add the typed token to `webtyp/css` and the typed recipe to `webtyp/widgetstyle` first — never patch with raw CSS at the leaf.
- Strict CSP (`style-src 'self'`, no inline styles, no external Google Fonts `<link>` unless served from `'self'` via `webtyp/font`).

## 2. Hero & Layout Rules on `webtyp/layout/landing`
- **Full-bleed photographic takeover:** On `herobanner`, never cover the hero photograph with an opaque white modal box (`As(Page)`). Use full-bleed photography (`PartMedia` with `AutoRotate()`), a bottom-weighted `HorizonVeil()` over `Root`, oversized `TextDisplay` headline + concise subtitle (`<= 25` words) in light ink directly in the high-contrast clearing, and **at most one primary CTA button** (`herobanner.PrimaryAction`).
- **Zero decorative clutter:**
  - Start every section directly with `<h1>` or `<h2>` — never add pre-heading `.eyebrow` kickers, `ALL CAPS` micro-labels, or `01`/`02` prefixes.
  - Never pad the bottom of the hero with a 3-4 column KPI/stat strip.
  - Never attach non-interactive decorative badges/chips inside `contentcard` items; let photography and plain typographic hierarchy carry the card.

## 3. Imagery Pipeline (`webtyp/image`)
- Declare every raster in `image.go` via `RenderImages() []image.Asset` as a static AST composite literal (**ui-images**).
- Every card in a visual grid (`Especialidades`, `Servicios`) must have **one unique, cohesive photograph** matching the container aspect ratio (`16:9` via `MediaBox(Aspect16x9)`) — never repeat the same photo on two cards in the same grid, and never leave broken `<img>` tags when an optional logo or photo is absent.

## 4. Calibrated Motion & Accessibility
- Interactive cards (`contentcard`) and media headers use single-source `widgetstyle` motion recipes (`HoverLift()`, `HoverZoom()`) backed by `webtyp/css` duration/easing tokens (`140ms–240ms`, smooth ease-out, explicit `transform`/`box-shadow`/`opacity` properties, never `transition: all`), automatically honoring `@media (prefers-reduced-motion: reduce)`.
- Every `Cue(widget.Hover, ...)` MUST have a matching `Cue(widget.Focus, ...)` (`components/conformance_test.go`).

## 5. Mandatory Live Visual QA (`webtyp` MCP)
- Before declaring any public site or theme change done, inspect `app_get_logs`, `browser_get_console`, and `browser_get_errors` (0 errors, 0 404s, 0 CSP reports), and capture screenshots of **both the opening desktop viewport, scrolled below-the-fold sections, and mobile (`390x844` via `browser_emulate_device`)**.
