---
name: web-typography
description: "Use when setting or fixing web typography — typeface selection and pairing, modular scales, fluid type with clamp(), line-height and measure, hierarchy and weights, variable fonts, font loading (preload, font-display, subsetting, size-adjust fallbacks to avoid CLS), and readability/accessibility requirements."
license: MIT
---

# Web Typography

## When to Use This Skill
- Picking fonts and sizes for a new site or design system
- Text looks cramped, too wide, or inconsistent
- Font loading causes flashes or layout shift

## Choosing typefaces
- One family (with weights) is often enough; two maximum — e.g., a sans for UI and a serif or display face for headings.
- Prioritise legibility at small sizes: open apertures, generous x-height, distinct `Il1` and `0O`.
- Check language coverage you need and the licence for web use.
- System stack is fast and native: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`.

## Scale
Pick a ratio (1.2 for dense UI, 1.25–1.333 for content) and derive steps:
```css
:root {
  --step--1: clamp(0.83rem, 0.80rem + 0.15vw, 0.90rem);
  --step-0:  clamp(1.00rem, 0.96rem + 0.20vw, 1.13rem);
  --step-1:  clamp(1.20rem, 1.13rem + 0.35vw, 1.41rem);
  --step-2:  clamp(1.44rem, 1.33rem + 0.55vw, 1.76rem);
  --step-3:  clamp(1.73rem, 1.56rem + 0.85vw, 2.20rem);
  --step-4:  clamp(2.07rem, 1.82rem + 1.25vw, 2.75rem);
}
```
Use `rem` so user font-size preferences apply; fluid `clamp()` avoids breakpoint jumps (tools like Utopia generate these).

## Readability
- Body text 16–20px; never below 16px for long-form on mobile.
- Line length 45–75 characters: `max-width: 65ch`.
- Line height ~1.5 for body, 1.1–1.25 for headings.
- Paragraph spacing ≥ 1em; left-aligned text (no justified on the web without hyphenation).
- `text-wrap: balance` for headings, `text-wrap: pretty` for paragraphs.
- Tabular numbers in tables: `font-variant-numeric: tabular-nums`.

## Hierarchy
Size, weight, colour, and spacing — use as few distinct styles as possible (5–7 text styles cover most products). Name them by role: `display`, `title`, `body`, `caption`, `label`.

## Loading fonts
```html
<link rel="preload" href="/fonts/inter-var.woff2" as="font" type="font/woff2" crossorigin>
```
```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-var.woff2") format("woff2");
  font-weight: 100 900;
  font-display: swap;
}
@font-face {               /* metric-matched fallback reduces CLS */
  font-family: "Inter Fallback";
  src: local("Arial");
  size-adjust: 107%; ascent-override: 90%;
}
body { font-family: "Inter", "Inter Fallback", sans-serif; }
```
- Self-host WOFF2, subset to needed characters, use variable fonts to replace multiple weight files.
- Preload only the one or two fonts used above the fold.

## Accessibility
- Support 200% zoom without loss of content; don't fix heights on text containers.
- Sufficient contrast; avoid thin weights for small text.
- Don't use images of text.
