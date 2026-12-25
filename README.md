# ui-micro-interactions — 60-Pattern UI Polish & Accessibility AI Skill

> **Expanded from findings in the [Facebook Reel by Braxton Bruzzy](https://facebook.com/reel/2286968352177796/)** (posted 24 Dec 2026, 6:32 PM IST · Public · 14 comments) into a **60-item UI micro-interaction & accessibility standard** for coding agents and product teams.

[![agentskills.io compatible](https://img.shields.io/badge/agentskills.io-compatible-brightgreen)](https://agentskills.io)
[![Works with Antigravity](https://img.shields.io/badge/Google%20Antigravity-supported-4285F4)](https://developers.google.com/gemini)
[![Works with Claude Code](https://img.shields.io/badge/Claude%20Code-supported-D97757)](https://docs.anthropic.com/en/docs/claude-code)
[![Works with Cursor](https://img.shields.io/badge/Cursor-supported-000000)](https://cursor.sh)

---

## Priority Philosophy

Ship **utility, safety, and accessibility first**. Gate decorative delight behind `prefers-reduced-motion: no-preference` and `@media (hover: hover) and (pointer: fine)`:

- **T1 — Utility, Safety & A11y:** Hold to confirm, skeleton handoff, button→progress, origin-aware menus, inline validation, undo toasts, focus rings, 44–48px touch targets, contrast.
- **T2 — Continuity & Forms:** Toggle squash, tab pill glide, search expand, auto-hiding header, bottom sheet swipe, drag reorder, smooth accordion.
- **T3 — Delight & Polish:** Magnetic buttons, velocity tilt, liquid heart, shared element transitions, confetti for rare milestones, card hover lift, animated theme switch.

---

## The 6 Categories (60 Items)

| Category | Range | Highlights |
| :--- | :---: | :--- |
| **Buttons & Controls** | `#1–#10` | Toggle squash, hold to confirm, magnetic button, button→progress, press scale, checkmark, disable in flight, Copy→Copied, slider readout, rolling quantity |
| **Navigation & Menus** | `#11–#20` | Tab pill glide, origin-aware menus, search expand, auto-hide header, scrollspy, breadcrumbs, scroll restore, command palette, bottom sheet, shared element transition |
| **Forms** | `#21–#30` | Inline blur validation, fix-focused errors, floating labels, show/hide password, live checklist, mobile keyboards, autofill/masks, autosave, char counter, gentle shake |
| **Loading & Feedback** | `#31–#40` | Skeleton fade, optimistic updates, real progress %, undo toast, empty states, error retry, offline/reconnected banners, blurred LQIP, pull to refresh, animated badges |
| **Gestures & Delight** | `#41–#50` | Velocity tilt, liquid heart, swipe rows, drag reorder, long-press previews, haptics, milestone confetti, smooth accordion, card hover lift, animated theme switch |
| **Accessibility** | `#51–#60` | Reduced motion, focus rings, 44–48px targets, contrast, not color alone, icon labels, full keyboard nav, scalable text, focus+hover tooltips, 150–300ms budget |

Reference files:
- Full 60-item matrix: [`skills/ui-micro-interactions/references/catalog.md`](./skills/ui-micro-interactions/references/catalog.md)
- Copy-paste React/TypeScript/CSS recipes: [`skills/ui-micro-interactions/references/patterns.md`](./skills/ui-micro-interactions/references/patterns.md)
- Motion tokens & reduced-motion guards: [`skills/ui-micro-interactions/references/tokens.css`](./skills/ui-micro-interactions/references/tokens.css)

---

## Interactive Playground

Open [`demo/index.html`](./demo/index.html) directly in any browser (zero build step, zero dependencies) to:
- Try live demos across **all 6 categories** (including `Cmd/Ctrl+K` command palette, auto-hiding header, password checklist, undo toast, offline banner, velocity tilt, liquid heart, and hover/focus tooltips).
- Toggle **Reduced motion** and **Dark / Light theme** in real time.
- Track audits with the built-in **60-item Audit Checklist** (saved in `localStorage`).

---

## Repository Structure

```text
ui-micro-interactions/
├── skills/ui-micro-interactions/
│   ├── SKILL.md                  # Canonical concise skill entry point
│   └── references/
│       ├── catalog.md            # Complete 60-item checklist & engineering matrix
│       ├── tokens.css            # Motion tokens, touch targets & reduced-motion guards
│       └── patterns.md           # Copy-paste React/TypeScript/CSS recipes
├── demo/
│   └── index.html                # Self-contained interactive playground + 60-item audit
├── .agents/skills -> ../skills   # Antigravity / OpenCode symlink
├── .claude/skills -> ../skills   # Claude Code symlink
├── .cursor/rules/ui-micro-interactions.mdc
├── GEMINI.md
├── CLAUDE.md
├── OPENCODE.md
├── .cursorrules
└── README.md
```

---

## Global Installation

```bash
# Antigravity / Gemini (~/.gemini/config/skills is symlinked to ~/.agents/skills)
cp -r skills/ui-micro-interactions ~/.agents/skills/ui-micro-interactions

# Claude Code
cp -r skills/ui-micro-interactions ~/.claude/skills/ui-micro-interactions
```

---

## Source

- Initial 10 findings: [Facebook Reel by Braxton Bruzzy](https://facebook.com/reel/2286968352177796/) (24 Dec 2026, 6:32 PM IST · Public · 14 comments)
- Expanded to 60 items across 6 categories, including mandatory WCAG and motion-budget accessibility guidelines.
