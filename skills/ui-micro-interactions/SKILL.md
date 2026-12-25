---
name: ui-micro-interactions
description: Use when building, refining, or auditing UI micro-interactions, buttons, menus, forms, loading states, feedback toasts, gestures, motion polish, or accessibility and reduced-motion guards.
---

# UI Micro-Interactions

## Overview

A 60-item, accessibility-first engineering guide covering **Buttons & Controls, Navigation & Menus, Forms, Loading & Feedback, Gestures & Delight, and Accessibility**. Prioritize clarity, safety, and usability before decorative polish.

## Priority Tiers

| Tier | Goal | Examples | Reduced-Motion Rule |
| :--- | :--- | :--- | :--- |
| **T1 — Utility & A11y** | Clarity, safety, WCAG baseline | Hold to confirm, skeleton handoff, button→progress, origin-aware menu, inline validation, undo toast, focus rings, 44–48px targets | Keep state/timing safety cues; swap motion for crisp opacity/color |
| **T2 — Continuity** | Spatial orientation & smooth flows | Toggle squash, tab pill glide, search expand, auto-hiding header, bottom sheet, smooth accordion, drag reorder | Snap immediately; preserve focus, scroll, and ARIA state |
| **T3 — Delight** | Tactile polish on fine pointers | Magnetic button, velocity tilt, liquid heart, shared element transitions, confetti, card hover lift, theme morph | Disable completely; render clean instant/static state |

## When to Use

```text
What are you building or reviewing?
├── Forms, loading, errors, destructive buttons, menus, or a11y? → Start with T1 (non-negotiable)
├── Tabs, collapsible search, headers, sheets, accordions, lists? → Apply T2
└── Marketing CTAs, swipeable card weight, likes, milestones? → Add T3 gated by reduced-motion + hover:hover
```

## Reference Files (Progressive Disclosure)

Load only what you need for the current task:

- **Complete 60-item catalog & audit matrix (items #1–#60):** [references/catalog.md](./references/catalog.md)
  - Buttons & Controls (`#1–#10`) · Navigation & Menus (`#11–#20`) · Forms (`#21–#30`)
  - Loading & Feedback (`#31–#40`) · Gestures & Delight (`#41–#50`) · Accessibility (`#51–#60`)
- **CSS motion tokens, touch targets & reduced-motion guards:** [references/tokens.css](./references/tokens.css)
- **Copy-paste React/TypeScript/CSS recipes:** [references/patterns.md](./references/patterns.md)
- **Interactive live playground + 60-item checklist:** `demo/index.html`

## Core Engineering Rules

1. **Stay in the 150–300 ms pocket:** Most UI transitions belong between `150ms` and `300ms`; reserve longer durations strictly for deliberate holds (`1000–1400ms`), real async progress, or rare milestones.
2. **Compositor first:** Animate `transform`, `opacity`, and `clip-path`. Avoid animating layout-heavy properties in loops, and stop `requestAnimationFrame` as soon as velocity/tilt settles.
3. **Never ship motion without the accessible fallback:** Enforce `@media (prefers-reduced-motion: reduce)` in CSS and `window.matchMedia('(prefers-reduced-motion: reduce)')` in JS listeners.
4. **Reward early, punish late in forms:** Validate on `blur`, clear errors live `onChange`, explain *how to fix* the problem, and move focus to the first invalid control.
5. **Color is never enough:** Pair status colors with icons, labels, or patterns; preserve `≥4.5:1` contrast, `≥44px` touch targets, visible `:focus-visible` rings, and keyboard/focus tooltips.
6. **Always provide non-gesture alternatives:** Every swipe action, drag reorder, or long-press preview needs an equivalent button/menu/keyboard path.

## Common Mistakes

| Mistake | Fix |
| :--- | :--- |
| Destructive hold fires on `Enter` repeat or gets stuck on tab-out | Ignore `event.repeat`; cancel on `blur`, `keyup`, `pointerleave`, `pointercancel` |
| Skeleton swaps jump layout or animate `background-position` | Share exact CSS Grid tracks; animate `transform: translateX()` sheen |
| Progress button allows double-submit or shifts sibling buttons | Lock `aria-busy`/`disabled`; reserve outer width/height |
| Dropdown zooms from `center` or `scale(0)` | Set `transform-origin` from trigger corner; scale from `0.92` |
| Form validates on the very first keystroke or hides labels | Validate on `blur`; use persistent floating labels |
| Tooltip only shows on mouse hover | Mirror on `:focus-visible` and dismiss on `Escape` |
| Magnetic / hover-lift effects fire on touchscreens | Gate on `@media (hover: hover) and (pointer: fine)` |
| Confetti or velocity tilt keeps burning frames | Auto-stop particles (`<2.5s`) and cancel `rAF` once settled |

## Source Attribution

Started from the 10-pattern [Facebook Reel by Braxton Bruzzy](https://facebook.com/reel/2286968352177796/) (posted 24 Dec 2026) and expanded into a 60-item UI micro-interaction & accessibility standard.
