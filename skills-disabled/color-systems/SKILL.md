---
name: color-systems
description: "Use when designing or refactoring a UI colour system — tonal scales in OKLCH, primitive vs semantic tokens, WCAG/APCA contrast, dark-mode palettes, interactive and status colours, data-visualisation palettes, colour-blind safety, and implementing tokens in CSS/Tailwind/Figma."
license: MIT
---

# Color Systems

## When to Use This Skill
- New product or design system palette
- Inconsistent hex values scattered through CSS
- Contrast failures or a muddy dark mode

## Layers
1. **Primitive scales** — `blue-50 … blue-950`, `gray-*`, `red-*` etc. Never used directly in components.
2. **Semantic tokens** — `--color-bg`, `--color-surface`, `--color-text`, `--color-text-muted`, `--color-border`, `--color-accent`, `--color-danger`, `--color-focus`.
3. **Component tokens** (optional) — `--button-primary-bg`.

Themes swap the semantic layer; components never change.

## Building scales in OKLCH
```css
:root {
  --blue-100: oklch(0.95 0.03 255);
  --blue-300: oklch(0.82 0.09 255);
  --blue-500: oklch(0.63 0.17 255);
  --blue-700: oklch(0.47 0.15 255);
  --blue-900: oklch(0.30 0.09 255);
}
```
- OKLCH lightness is perceptually even, so equal steps look equal across hues.
- Keep hue roughly constant; lower chroma at the extremes to stay in gamut.
- Generate 10–12 steps; test them side by side.

## Contrast
- WCAG 2.x: body text ≥ 4.5:1, large text (≥ 24px or 19px bold) ≥ 3:1, UI components and focus indicators ≥ 3:1 against adjacent colours.
- Map scale steps to roles that pass: e.g., text on `bg` uses step ≥ 700 in light mode.
- Check every semantic pair in both themes, automatically if possible.

## Dark mode
- Not inverted: use dark greys (not pure black) for backgrounds, lighter surfaces for elevation.
- Reduce saturation of accents; bright saturated colours vibrate on dark backgrounds.
- Re-check contrast; muted text often fails.

## Status and data
- Status: success, warning, danger, info — each with bg, border, text, and icon variants.
- Don't rely on colour alone: pair with icons, labels, patterns.
- Charts: categorical palette of 6–8 distinguishable hues; sequential (one hue light→dark) and diverging palettes for magnitudes. Test with colour-blindness simulators.

## Documentation
For each semantic token: value per theme, intended use, approved pairings, contrast ratio.

## Rules
- One accent colour for primary actions; restraint makes it meaningful.
- Brand colour ≠ interactive colour if the brand colour fails contrast.
- Name tokens by role, not appearance (`danger`, not `red`).
