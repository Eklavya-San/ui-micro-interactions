---
name: ui-micro-interactions
description: Use when building, polishing, or auditing UI micro-interactions, transitions, buttons, menus, tabs, forms, loading/error states, toasts, gestures, tooltips, touch targets, focus rings, or prefers-reduced-motion.
---

# UI Micro-Interactions

## Overview

60-item UI micro-interaction and accessibility standard covering **Buttons & Controls, Navigation & Menus, Forms, Loading & Feedback, Gestures & Delight, and Accessibility**. Ship utility, safety, and WCAG compliance (T1) before continuity (T2) or delight (T3).

## Priority Tiers

| Tier | Goal | Examples | Reduced-Motion Rule |
| :--- | :--- | :--- | :--- |
| **T1 — Utility & A11y** | Prevent errors, clarify state, meet WCAG baseline | Hold to confirm, skeleton handoff, button→progress, origin-aware menu, inline validation, undo toast, focus rings, 44–48px targets | Preserve timing and state cues; swap motion for opacity/color/text changes (`≤90ms`) |
| **T2 — Continuity** | Preserve spatial context across state changes | Toggle squash, tab pill glide, search expand, auto-hide header, bottom sheet, smooth accordion, drag reorder | Snap state directly; preserve focus, scroll offset, and ARIA attributes |
| **T3 — Delight** | Optional tactile polish on fine pointers | Magnetic button, velocity tilt, liquid heart, shared element transitions, confetti, card hover lift, theme morph | Disable completely; render static resting state (gate on `@media (hover: hover) and (pointer: fine)`) |

## When to Use

```text
What are you building or auditing?
├── Destructive actions, forms, async/loading, errors, menus, tooltips, or a11y? → Ship T1 first (mandatory)
├── Tabs, search trays, headers, bottom sheets, accordions, or reorderable lists? → Add T2 after T1
└── Marketing CTAs, tilt cards, likes, theme morph, or rare milestones? → Add T3 only under reduced-motion: no-preference + hover: hover
```

Skip decorative motion on dense data tables, high-frequency data-entry grids, and urgent error/confirmation paths.

## Reference Files (Progressive Disclosure)

Load only the file needed for the current task:

- **60-item catalog & audit matrix (`#1–#60`):** [references/catalog.md](./references/catalog.md)
  - Buttons & Controls (`#1–#10`) · Navigation & Menus (`#11–#20`) · Forms (`#21–#30`)
  - Loading & Feedback (`#31–#40`) · Gestures & Delight (`#41–#50`) · Accessibility (`#51–#60`)
- **CSS motion tokens, touch targets & reduced-motion guards:** [references/tokens.css](./references/tokens.css)
- **Copy-paste React/TypeScript/CSS recipes:** [references/patterns.md](./references/patterns.md)
- **Interactive playground + 60-item audit checklist:** `demo/index.html` (repo root)

## Core Engineering Rules

1. **Stay within `150–300ms`:** Use `150–300ms` for standard UI transitions (`90–120ms` for press/instant feedback). Reserve `>300ms` strictly for destructive holds (`1000–1400ms`), live async progress, or rare milestones (`<2.5s`).
2. **Animate compositor properties only:** Animate `transform`, `opacity`, and `clip-path` — never `width`, `height`, `top`, `left`, or `background-position` in loops. Cancel `requestAnimationFrame` once motion or tilt settles.
3. **Ship every animation with reduced-motion handling:** Enforce `@media (prefers-reduced-motion: reduce)` in CSS (`references/tokens.css`) and `window.matchMedia('(prefers-reduced-motion: reduce)')` in JS listeners. Keep `--mi-duration-hold` active for safety.
4. **Validate on `blur`, clear on `change`:** Trigger field errors on `blur` (never on the first keystroke), clear immediately on valid `input`/`change`, link actionable fix copy via `aria-describedby`, and focus the first invalid field on submit.
5. **Never rely on color alone:** Pair status color with an icon or text label. Maintain `≥4.5:1` text contrast (`≥3:1` large text/UI), `≥44×44px` hit targets, `≥2px` `:focus-visible` outlines, and tooltips triggered by both hover and `:focus-visible` (dismissible via `Escape`).
6. **Provide non-gesture alternatives:** Pair every swipe action, drag reorder, and long-press preview with an equivalent button, menu item, or keyboard path.
7. **Lock in-flight actions and stabilize layout:** Set `disabled`/`aria-disabled="true"` and `aria-busy="true"` during async requests, keep outer button dimensions fixed, and announce state outcomes via `aria-live="polite"`.

## Common Mistakes

| Mistake | Fix |
| :--- | :--- |
| Destructive hold fires on `Enter` repeat or sticks on tab-out | Ignore `event.repeat`; cancel on `pointerup`, `pointerleave`, `pointercancel`, `keyup`, `blur` |
| Hold-to-confirm timer collapses under reduced motion | Keep `--mi-duration-hold` (`1200ms`) for safety; drop shake/bounce only |
| Skeleton swap causes layout jump or animates `background-position` | Match final CSS Grid/flex tracks; animate `transform: translateX()` sheen |
| Progress button allows double-submit or shifts sibling buttons | Set `disabled` + `aria-busy="true"`; reserve fixed outer width and height |
| Dropdown zooms from `center` or `scale(0)` | Set `transform-origin` to trigger corner; scale from `0.92 → 1` with `opacity` |
| Form validates on first keystroke or hides labels | Validate on `blur`, re-check on `change`; use persistent `<label>` or floating label |
| Tooltip opens on mouse hover only | Mirror on `:focus-visible` and dismiss on `Escape` without stealing focus |
| Magnetic or hover-lift sticks on touchscreens | Gate on `@media (hover: hover) and (pointer: fine)` |
| Confetti or tilt loop keeps burning frames | Auto-clear particles in `<2.5s`; cancel `rAF` once velocity/delta settles |

## Source Attribution

Expanded from the 10-pattern [Facebook Reel by Braxton Bruzzy](https://facebook.com/reel/2286968352177796/) (posted 24 Dec 2026) into a 60-item UI micro-interaction & accessibility standard.
