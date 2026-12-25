# Antigravity Workspace Guidelines - ui-micro-interactions

- **Primary Skill**: For any UI polish, micro-interaction, form feedback, loading state, gesture, or accessibility task, use `ui-micro-interactions` (`.agents/skills/ui-micro-interactions/SKILL.md`).
- **Complete 60-Item Standard**: Reference `skills/ui-micro-interactions/references/catalog.md` across Buttons (`#1–#10`), Navigation (`#11–#20`), Forms (`#21–#30`), Loading & Feedback (`#31–#40`), Gestures & Delight (`#41–#50`), and Accessibility (`#51–#60`).
- **Prioritize Utility & A11y**: Ship Tier 1 patterns and accessibility rules (`#51–#60`) first before Tier 3 polish (`magnetic`, `velocity tilt`, `liquid heart`, `confetti`).
- **Reduced Motion**: Every interaction must honor `prefers-reduced-motion: reduce`; most UI transitions belong around `150–300ms`.
