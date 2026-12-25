# Antigravity Workspace Guidelines — ui-micro-interactions

- **Primary Skill:** Load `ui-micro-interactions` (`.agents/skills/ui-micro-interactions/SKILL.md`) for UI micro-interactions, transitions, buttons, menus, forms, loading/error states, gestures, or accessibility work.
- **References:**
  - 60-item matrix (`#1–#60`): `skills/ui-micro-interactions/references/catalog.md`
  - React/TypeScript/CSS recipes: `skills/ui-micro-interactions/references/patterns.md`
  - Motion tokens & guards: `skills/ui-micro-interactions/references/tokens.css`
  - Live playground & audit checklist: `demo/index.html`
- **Priority Order:** Implement **T1** (utility, safety, WCAG `#51–#60`) before **T2** (continuity) and **T3** (delight).
- **Guardrails:** Keep transitions in `150–300ms` (except `1000–1400ms` holds), animate compositor properties only, enforce `prefers-reduced-motion: reduce` (keeping `--mi-duration-hold`), and gate T3 pointer effects on `@media (hover: hover) and (pointer: fine)`.
