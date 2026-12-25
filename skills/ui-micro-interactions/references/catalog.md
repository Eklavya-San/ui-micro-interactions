# UI Micro-Interactions — Complete 60-Item Catalog

Practical engineering reference across 6 categories. Tiers indicate priority:
- **T1 — Utility / Safety / A11y:** Build by default on every product screen.
- **T2 — Continuity / Forms:** High clarity and reduced friction in flows.
- **T3 — Delight / Polish:** Optional personality; gate behind `prefers-reduced-motion: no-preference`.

---

## 1. Buttons and Controls (1–10)

| # | Pattern | Tier | Implementation Spec | Reduced-Motion Fallback |
| :-: | :--- | :-: | :--- | :--- |
| 1 | **Toggle squash** | T2 | `role="switch"` knob elongates (`scaleX(1.28)` / wider on `:active`) while sliding, then settles round. | Slide/snap without stretch. |
| 2 | **Hold to confirm** | T1 | Destructive button fills linearly over `1000–1400ms`; cancel on `pointerup`, `pointerleave`, `pointercancel`, `keyup`, `blur`. Ignore `e.repeat`. | Keep hold timer & color fill; drop shake/bounce. |
| 3 | **Magnetic buttons** | T3 | Body tracks cursor (`0.22×`, clamp `≤10px`); inner label shifts slightly further (`+0.14×`). Fine pointers only. | Disable completely (`0px` offset). |
| 4 | **Button morphs to progress bar** | T1 | Single control transitions `idle → loading → done/error → idle`; fixed outer footprint avoids sibling jump. | Keep button full height; show inline fill + `%` text. |
| 5 | **Press feedback** | T1 | Active tap scales down subtly (`scale(0.97)`) for `90–120ms`. | Use border/background contrast shift instead of scale. |
| 6 | **Success checkmark** | T1 | Replace submit label briefly with crisp checkmark + `aria-live` `"Saved"` / `"Submitted"`. | Swap icon instantly without stroke-draw animation. |
| 7 | **Disable while processing** | T1 | Lock `disabled` / `aria-disabled="true"` + `aria-busy="true"` while async request is in flight. | Identical (behavioral safety). |
| 8 | **Copy → "Copied"** | T1 | Switch label/icon to `"Copied"` with checkmark for `1500–2000ms`, announce via `aria-live="polite"`; handle clipboard errors. | Identical label swap without bounce. |
| 9 | **Slider live value** | T1 | Floating/adjacent readout follows thumb during `input` drag; support arrow keys (`aria-valuetext`). | Update value readout immediately; no pop scale. |
| 10 | **Rolling quantity counter** | T2 | Vertical digit reel (`translateY`) rolls up on increment, down on decrement; keep button width `tabular-nums`. | Swap digit cleanly in place. |

---

## 2. Navigation and Menus (11–20)

| # | Pattern | Tier | Implementation Spec | Reduced-Motion Fallback |
| :-: | :--- | :-: | :--- | :--- |
| 11 | **Tab pill glide** | T2 | Asymmetric leading/trailing edge transitions (`~75ms` delay on trailing); re-measure with `ResizeObserver`. | Move pill directly (`transition: none`). |
| 12 | **Origin-aware menus** | T1 | Set `transform-origin` from trigger corner/center; animate `scale(0.92→1)` + `opacity`. Restore focus on `Escape`. | Short opacity fade only (`≤90ms`), no scale. |
| 13 | **Search icon expands** | T2 | Unfold input tray with CSS Grid `0fr→1fr` (no magic widths), focus input on open, collapse on `Escape` when empty. | Toggle visibility/width instantly; keep focus logic. |
| 14 | **Auto-hiding header** | T2 | Hide sticky header on scroll down past threshold (`~80px`), reveal promptly on scroll up or focus-within. | Keep visible or fade without sliding travel. |
| 15 | **Active section scrollspy** | T2 | `IntersectionObserver` tracks visible headings/sections and sets `aria-current="location"` on nav link. | Identical state update; instant indicator swap. |
| 16 | **Breadcrumbs for deep pages** | T1 | Semantic `<nav aria-label="Breadcrumb"><ol>` with `aria-current="page"` on final item. | Static/instant navigation. |
| 17 | **Scroll restoration on back** | T1 | Preserve scroll offset per history entry (`history.scrollRestoration` or router store) across back/forward navigation. | Jump cleanly to restored position. |
| 18 | **Command palette** | T2 | `Cmd/Ctrl+K` modal with live fuzzy filter, arrow-key selection, `Enter` execute, `Escape` close + focus return. | Open/close via opacity without zoom travel. |
| 19 | **Swipe-to-dismiss bottom sheet** | T2 | Track drag `dy`; dismiss if past velocity/distance threshold (`~30%` height), else snap back; provide close button. | Dismiss/close instantly with no momentum slide. |
| 20 | **Shared element transitions** | T3 | View Transitions API (`view-transition-name`) or FLIP morph from card image/title into detail header. | Cross-fade or instant route swap. |

---

## 3. Forms (21–30)

| # | Pattern | Tier | Implementation Spec | Reduced-Motion Fallback |
| :-: | :--- | :-: | :--- | :--- |
| 21 | **Inline validation on blur** | T1 | Validate after field leaves focus (`onBlur`), then re-validate eagerly `onChange` once invalid (reward early, punish late). | Identical timing. |
| 22 | **Actionable error messages** | T1 | Explain *what* failed and *how to fix it* (e.g., `"Use at least 8 characters with 1 number"`). Bind with `aria-describedby`. | Identical. |
| 23 | **Persistent floating labels** | T1 | Never rely solely on placeholders; float label above input via `:placeholder-shown` + `:focus` so context remains visible. | Move/place label cleanly without slide delay. |
| 24 | **Show/hide password** | T1 | Trailing button toggles `type="password"` / `"text"` with dynamic `aria-label` + `aria-pressed`. | Identical. |
| 25 | **Live password checklist** | T1 | Check rules live with icon + text (not color alone) as user types; use `aria-live="polite"` sparingly. | Identical. |
| 26 | **Right mobile keyboard** | T1 | Set semantic `type` and `inputmode` (`email`, `tel`, `numeric`, `decimal`, `url`, `search`, `enterkeyhint`). | Identical. |
| 27 | **Autofill and input masks** | T1 | Add standard `autocomplete` tokens (`given-name`, `email`, `one-time-code`, `cc-number`); mask display gently without fighting paste. | Identical. |
| 28 | **Autosave + "Saved" indicator** | T1 | Debounce saves (`500–1000ms`); surface clear states: `Saving…` / `Saved just now` / `Save failed — Retry`. | Identical. |
| 29 | **Character counter near limit** | T1 | Show live count once ≥75–80% of limit (or always for strict limits); warn clearly when exceeded (`aria-live`). | Identical. |
| 30 | **Gentle invalid submit shake** | T2 | Short horizontal shake (`±4–6px`, `~320ms`) on error summary or field *plus* focus first invalid input. | Focus + high-contrast error border, zero shake. |

---

## 4. Loading and Feedback (31–40)

| # | Pattern | Tier | Implementation Spec | Reduced-Motion Fallback |
| :-: | :--- | :-: | :--- | :--- |
| 31 | **Skeleton-to-content fade** | T1 | Share exact grid geometry; cross-fade shimmer out (`transform` slide) and real content in (`aria-busy="false"`). | Stop shimmer; instant/short opacity swap. |
| 32 | **Optimistic updates** | T1 | Toggle like/save/bookmark immediately; roll back cleanly with an explanatory toast if the request fails. | Instant state change without pop scale. |
| 33 | **Real progress percentages** | T1 | Report actual bytes/steps when computable; fall back to honest indeterminate state instead of fake stalling at `99%`. | Update numeric `%` and flat bar fill. |
| 34 | **Undo in toasts** | T1 | For reversible actions, fire immediately and show a `5–8s` toast with `"Undo"` button; pause timer on hover/focus. | Instant show/hide toast without slide swoop. |
| 35 | **Helpful empty states** | T1 | Explain why the view is empty and provide one primary next action (e.g., `"Create your first project"`). | Static. |
| 36 | **Error screens with retry** | T1 | Plain-language cause, safe fallback, and a working `"Retry"` CTA (plus copyable error code when helpful). | Static. |
| 37 | **Offline & reconnected banners** | T1 | Listen to `online`/`offline` + failed fetches; show persistent offline bar and brief `"Back online"` confirmation. | Instant show/hide without vertical bounce. |
| 38 | **Blurred image placeholders** | T2 | Low-res LQIP or aspect-ratio dominant background underneath `<img>`; fade crisp image in `onLoad` (`decoding="async"`). | Swap crisp image cleanly with minimal fade. |
| 39 | **Pull to refresh** | T2 | Touch overscroll reveals progress indicator, triggers reload past threshold, snaps cleanly when settled. | Keep spinner/text status without elastic pull stretch. |
| 40 | **Animated notification badges** | T3 | Subtle pop when count increases; keep `aria-label` reading full count (`"3 unread notifications"`). | Update count text immediately without bounce. |

---

## 5. Gestures and Delight (41–50)

| # | Pattern | Tier | Implementation Spec | Reduced-Motion Fallback |
| :-: | :--- | :-: | :--- | :--- |
| 41 | **Velocity tilt on drag** | T3 | Smoothly map horizontal drag speed `vx` to clamped rotation (`±12deg`); spring back to `0deg` and cancel `rAF` when settled. | Drag translates cleanly at `0deg`. |
| 42 | **Liquid-fill favourite heart** | T3 | SVG `<clipPath>` heart over rising sloshing sine wave + subtle pop; crisp stroke visible at all frames. | Instant solid fill toggle. |
| 43 | **Swipe actions on list rows** | T2 | Horizontal drag reveals archive/delete buttons; always provide an equivalent visible menu/button for desktop & keyboard. | Instant reveal / standard button fallback. |
| 44 | **Drag to reorder** | T2 | Animate siblings smoothly making room (`transform`); always include keyboard reorder (`Space` grab + arrows) and `aria-live`. | Instant position swap; preserve clear drop indicator. |
| 45 | **Long-press previews** | T3 | Hold (`~450ms`) previews card/item without committing navigation; support standard click/context menu too. | Instant preview popover without zoom bounce. |
| 46 | **Haptics for key actions** | T3 | Subtle `navigator.vibrate(10)` only on mobile key confirmations (toggle, hold complete, reorder drop) — never spam. | Respect OS haptics/reduced feedback. |
| 47 | **Confetti for major milestones** | T3 | Reserve strictly for rare big wins (first publish, onboarding complete); stop particles quickly (`<2.5s`) and clean up canvas. | Skip particles; show celebratory message/badge. |
| 48 | **Smooth accordion expansion** | T2 | CSS Grid `grid-template-rows: 0fr → 1fr` on inner `overflow: hidden` wrapper; rotate chevron indicator. | Toggle open/closed immediately. |
| 49 | **Card lift on hover** | T3 | Subtle `translateY(-4px)` + shadow deepen strictly under `@media (hover: hover) and (pointer: fine)`. | Border color highlight only, zero lift. |
| 50 | **Animated theme switch** | T3 | Smooth icon swap + optional View Transition radial reveal for light/dark toggle; persist choice in `localStorage`. | Instant theme swap. |

---

## 6. Accessibility (51–60) — Mandatory Baseline

| # | Requirement | Standard | Verification Check |
| :-: | :--- | :--- | :--- |
| 51 | **Respect reduced-motion** | `@media (prefers-reduced-motion: reduce)` + JS `matchMedia` | Enable OS reduced motion and confirm Tier 3 stops & movement snaps. |
| 52 | **Visible focus rings** | `:focus-visible` outline (`≥2px`, offset `2px`, `≥3:1` contrast) | Tab through entire page; focus is never invisible or clipped. |
| 53 | **44–48 px touch targets** | `min-width: 44px; min-height: 44px` on interactive controls (or padding hit-area) | Inspect clickable bounds at 375px mobile width. |
| 54 | **Strong text contrast** | WCAG AA: `≥4.5:1` body text, `≥3:1` large text & UI borders/icons | Check both dark and light themes with contrast checker. |
| 55 | **Never rely on color alone** | Pair color with icon, label, underline, pattern, or shape | View screen in grayscale; errors, statuses, and active tabs stay clear. |
| 56 | **Screen reader labels on icons** | Every icon-only button has descriptive `aria-label`; decorative SVGs have `aria-hidden="true"` | Audit with accessibility tree / VoiceOver. |
| 57 | **Full keyboard navigation** | Roving `tabindex` on tabs/menus, `Escape` closes overlays, focus trapped in modals & restored on close | Complete core flows using keyboard only. |
| 58 | **Text scales without breaking** | Use `rem`, avoid fixed pixel heights on text boxes, allow wrapping | Zoom browser text to `200%` — no overlap or clipped copy. |
| 59 | **Tooltips on focus AND hover** | Trigger tooltips on `:hover` and `:focus-visible`, dismiss on `Escape`, link with `aria-describedby` | Tab to trigger — tooltip appears reliably. |
| 60 | **150–300 ms transition budget** | Standard UI feedback stays crisp at `150–300ms` (exceptions: hold-to-confirm, long progress, celebratory settle) | Inspect CSS durations; no sluggish `600ms+` clicks/menus. |
