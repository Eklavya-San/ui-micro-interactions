# UI Micro-Interactions — Reference Implementations

All 10 patterns from the [Braxton Bruzzy findings](https://facebook.com/reel/2286968352177796/), ordered by practical utility tier. Examples use minimal React/TypeScript + CSS and rely on tokens from [tokens.css](./tokens.css).

---

## Helper: Dynamic `prefers-reduced-motion` Hook

```ts
import { useEffect, useState } from "react";

export function usePrefersReducedMotion(): boolean {
  const [reduced, setReduced] = useState(
    () =>
      typeof window !== "undefined" &&
      window.matchMedia("(prefers-reduced-motion: reduce)").matches
  );

  useEffect(() => {
    const mq = window.matchMedia("(prefers-reduced-motion: reduce)");
    const onChange = (e: MediaQueryListEvent) => setReduced(e.matches);
    mq.addEventListener("change", onChange);
    return () => mq.removeEventListener("change", onChange);
  }, []);

  return reduced;
}
```

---

## Tier 1 — High-Utility (Clarity, Feedback & Safety)

### 1. Hold to Confirm

Replaces intrusive delete confirmation modals with a deliberate, cancelable press-and-hold gesture.

- **Duration:** `1000–1400ms` (too short causes accidents; too long feels broken).
- **Cancel triggers:** `pointerup`, `pointerleave`, `pointercancel`, `keyup`, `blur`.
- **Keyboard:** Hold `Space` or `Enter`; always ignore `event.repeat`.
- **Reduced motion:** Keep the hold duration and fill progress (safety behavior), disable bounce/shake.

```tsx
import { useCallback, useEffect, useRef, useState } from "react";

interface HoldToConfirmProps {
  onConfirm: () => void;
  durationMs?: number;
  label?: string;
}

export function HoldToConfirm({
  onConfirm,
  durationMs = 1200,
  label = "Hold to delete",
}: HoldToConfirmProps) {
  const [state, setState] = useState<"idle" | "holding" | "done">("idle");
  const timerRef = useRef<number | null>(null);

  const cancel = useCallback(() => {
    if (timerRef.current !== null) {
      window.clearTimeout(timerRef.current);
      timerRef.current = null;
    }
    setState((prev) => (prev === "done" ? "done" : "idle"));
  }, []);

  const start = useCallback(() => {
    if (state !== "idle") return;
    setState("holding");
    timerRef.current = window.setTimeout(() => {
      timerRef.current = null;
      setState("done");
      onConfirm();
    }, durationMs);
  }, [durationMs, onConfirm, state]);

  useEffect(() => cancel, [cancel]);

  return (
    <button
      type="button"
      className="mi-hold"
      data-state={state}
      style={{ ["--mi-hold-ms" as string]: `${durationMs}ms` }}
      onPointerDown={(e) => {
        if (e.button !== 0) return;
        e.currentTarget.setPointerCapture(e.pointerId);
        start();
      }}
      onPointerUp={cancel}
      onPointerCancel={cancel}
      onBlur={cancel}
      onKeyDown={(e) => {
        if ((e.key === " " || e.key === "Enter") && !e.repeat) {
          e.preventDefault();
          start();
        }
      }}
      onKeyUp={(e) => {
        if (e.key === " " || e.key === "Enter") cancel();
      }}
      aria-live="polite"
    >
      <span className="mi-hold__fill" aria-hidden="true" />
      <span className="mi-hold__label">
        {state === "done" ? "Deleted" : state === "holding" ? "Keep holding…" : label}
      </span>
    </button>
  );
}
```

```css
.mi-hold {
  position: relative;
  overflow: hidden;
  isolation: isolate;
  touch-action: none;
  user-select: none;
}
.mi-hold__fill {
  position: absolute;
  inset: 0;
  z-index: -1;
  background: currentColor;
  opacity: 0.22;
  transform: scaleX(0);
  transform-origin: left center;
  transition: transform 180ms var(--mi-ease-out);
}
.mi-hold[data-state="holding"] .mi-hold__fill {
  transform: scaleX(1);
  transition: transform var(--mi-hold-ms, var(--mi-duration-hold)) linear;
}
.mi-hold[data-state="done"] .mi-hold__fill {
  transform: scaleX(1);
  transition: none;
}
```

---

### 2. Skeleton Handoff

Overlaps the skeleton placeholder and loaded content in the **exact same grid cell** so geometry never shifts during handoff.

- **Key rule:** Shimmer animates `transform: translateX()`, not `background-position`.
- **Reduced motion:** Stop shimmer sweep and swap via instant/short opacity only.

```css
.mi-handoff {
  display: grid;
}
.mi-handoff > * {
  grid-area: 1 / 1;
  transition:
    opacity var(--mi-duration-morph) var(--mi-ease-out),
    transform var(--mi-duration-morph) var(--mi-ease-out);
}
.mi-handoff__skeleton {
  opacity: 1;
  transform: none;
}
.mi-handoff__content {
  opacity: 0;
  transform: translateY(6px);
  pointer-events: none;
}
.mi-handoff[data-loaded="true"] .mi-handoff__skeleton {
  opacity: 0;
  pointer-events: none;
}
.mi-handoff[data-loaded="true"] .mi-handoff__content {
  opacity: 1;
  transform: none;
  pointer-events: auto;
}

.mi-shimmer {
  position: relative;
  overflow: hidden;
  background: var(--skeleton-base, rgba(148, 163, 184, 0.16));
}
.mi-shimmer::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(
    90deg,
    transparent,
    var(--skeleton-sheen, rgba(255, 255, 255, 0.22)),
    transparent
  );
  transform: translateX(-100%);
  animation: mi-shimmer-slide 1.4s ease-in-out infinite;
}
@keyframes mi-shimmer-slide {
  to { transform: translateX(100%); }
}
@media (prefers-reduced-motion: reduce) {
  .mi-shimmer::after { animation: none; opacity: 0; }
  .mi-handoff__content { transform: none; }
}
```

---

### 3. Button to Progress

Single control transitions `idle → loading → success/error → idle` without moving neighboring toolbar controls.

- **Layout stability:** Wrap inside a fixed/min-width container matching the idle button footprint.
- **Double-submit safety:** Set `disabled` or ignore clicks while `state === "loading"`; set `aria-busy="true"`.
- **Reduced motion:** Keep button height full; render flat progress bar/fill + percentage text.

```css
.mi-btn-prog {
  position: relative;
  min-width: 168px;
  height: 44px;
  display: inline-grid;
  place-items: center;
}
.mi-btn-prog__shell {
  position: relative;
  overflow: hidden;
  width: 100%;
  height: 44px;
  border-radius: 999px;
  display: grid;
  place-items: center;
  transition:
    height var(--mi-duration-morph) var(--mi-ease-in-out),
    background-color var(--mi-duration-fast) var(--mi-ease-out);
}
.mi-btn-prog[data-state="loading"] .mi-btn-prog__shell {
  height: 10px;
}
.mi-btn-prog__bar {
  position: absolute;
  inset: 0;
  transform: scaleX(var(--progress, 0));
  transform-origin: left center;
  transition: transform 120ms linear;
}
@media (prefers-reduced-motion: reduce) {
  .mi-btn-prog[data-state="loading"] .mi-btn-prog__shell {
    height: 44px; /* no morph resize; keep clear label + fill */
  }
}
```

---

### 4. Origin-Aware Menu

Anchors `transform-origin` to the trigger corner so menus visually unfold from the control that opened them.

- **Start scale:** `0.92` (never `0`).
- **Timing:** Open `160ms` ease-out, close `110ms` ease-in.
- **Accessibility:** `aria-expanded`, `aria-controls`, `Escape` closes and restores focus to trigger.

```css
.mi-menu {
  transform-origin: var(--mi-origin, top right);
  opacity: 0;
  transform: scale(var(--mi-menu-scale-from));
  pointer-events: none;
  transition:
    opacity var(--mi-duration-instant) var(--mi-ease-in),
    transform var(--mi-duration-instant) var(--mi-ease-in);
}
.mi-menu[data-open="true"] {
  opacity: 1;
  transform: scale(1);
  pointer-events: auto;
  transition:
    opacity var(--mi-duration-fast) var(--mi-ease-out),
    transform var(--mi-duration-fast) var(--mi-ease-out);
}
```

Compute dynamic origin when trigger placement varies (e.g., viewport-flipped popovers):

```ts
function setMenuOrigin(trigger: HTMLElement, menu: HTMLElement) {
  const t = trigger.getBoundingClientRect();
  const m = menu.getBoundingClientRect();
  const ox = t.left + t.width / 2 - m.left;
  const oy = t.top + t.height / 2 - m.top;
  menu.style.setProperty("--mi-origin", `${ox}px ${oy}px`);
}
```

---

## Tier 2 — Navigation & State Continuity

### 5. Toggle Squash

Switch knob elongates briefly mid-flight, then settles back into a circle.

- **Accessibility:** `<button role="switch" aria-checked={checked}>`.
- **Technique:** Keyframe stretch on `width` or `scaleX` (with origin pinned to trailing edge) paired with `translateX`.

```css
.mi-toggle {
  position: relative;
  width: 56px;
  height: 32px;
  border-radius: 999px;
}
.mi-toggle__knob {
  position: absolute;
  top: 4px;
  left: 4px;
  width: 24px;
  height: 24px;
  border-radius: 999px;
  transition:
    transform var(--mi-duration-base) var(--mi-ease-spring),
    width var(--mi-duration-fast) var(--mi-ease-out);
}
.mi-toggle[aria-checked="true"] .mi-toggle__knob {
  transform: translateX(24px);
}
.mi-toggle:active .mi-toggle__knob {
  width: 30px;
}
.mi-toggle[aria-checked="true"]:active .mi-toggle__knob {
  transform: translateX(18px);
}
```

For animated mid-flight stretch on click/toggle change (even on brief taps), trigger a `squash` animation class or Web Animation API keyframe on `scaleX: [1, 1.28, 1]`. Disable squash under `prefers-reduced-motion`.

---

### 6. Tab Pill Glide

Asymmetric transition delays make the **leading edge** dart ahead while the **trailing edge** catches up.

```ts
function updateTabPill(
  container: HTMLElement,
  activeTab: HTMLElement,
  pill: HTMLElement,
  prevIndex: number,
  nextIndex: number
) {
  const cRect = container.getBoundingClientRect();
  const tRect = activeTab.getBoundingClientRect();
  const left = tRect.left - cRect.left;
  const right = cRect.right - tRect.right;
  const movingRight = nextIndex >= prevIndex;

  pill.style.setProperty(
    "--left-transition",
    movingRight ? "var(--mi-pill-trail)" : "var(--mi-pill-lead)"
  );
  pill.style.setProperty(
    "--right-transition",
    movingRight ? "var(--mi-pill-lead)" : "var(--mi-pill-trail)"
  );
  pill.style.left = `${left}px`;
  pill.style.right = `${right}px`;
}
```

```css
.mi-tabs__pill {
  position: absolute;
  top: 4px;
  bottom: 4px;
  border-radius: 999px;
  transition:
    left var(--left-transition, var(--mi-pill-lead)),
    right var(--right-transition, var(--mi-pill-lead));
}
```

Always attach a `ResizeObserver` on the tab container to snap (`transition: none` for one frame) on viewport resize so the pill stays aligned without lagging.

---

### 7. Search Expand

Unfolds a compact icon into a full input tray using CSS Grid `0fr → 1fr` (no hardcoded magic widths).

```css
.mi-search {
  display: inline-flex;
  align-items: center;
  border-radius: 999px;
}
.mi-search__tray {
  display: grid;
  grid-template-columns: 0fr;
  transition: grid-template-columns var(--mi-duration-base) var(--mi-ease-out);
}
.mi-search[data-open="true"] .mi-search__tray {
  grid-template-columns: 1fr;
}
.mi-search__inner {
  overflow: hidden;
  min-width: 0;
}
.mi-search__input {
  width: 220px;
  opacity: 0;
  transition: opacity var(--mi-duration-fast) var(--mi-ease-out);
}
.mi-search[data-open="true"] .mi-search__input {
  opacity: 1;
}
```

- Open: set `data-open="true"` and call `input.focus({ preventScroll: true })`.
- Close on `Escape` or blur when `input.value.trim() === ""`, restoring focus to the icon button.

---

## Tier 3 — Delight & Polish (Gate Behind `prefers-reduced-motion: no-preference`)

### 8. Magnetic Button

Button leans toward the cursor (`0.22×`); inner label moves slightly further (`0.34×`) for subtle layered depth.

- **Guard:** Fine pointers only (`window.matchMedia("(hover: hover) and (pointer: fine)")`) AND not reduced motion.
- **Clamp:** Keep body translation `≤ 10px` and label `≤ 15px` so the clickable box never feels slippery.

```ts
function attachMagnetic(btn: HTMLElement, label: HTMLElement) {
  const canMagnet = () =>
    window.matchMedia("(hover: hover) and (pointer: fine)").matches &&
    !window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  const clamp = (v: number, max: number) => Math.max(-max, Math.min(max, v));

  const onMove = (e: PointerEvent) => {
    if (!canMagnet()) return;
    const r = btn.getBoundingClientRect();
    const dx = e.clientX - (r.left + r.width / 2);
    const dy = e.clientY - (r.top + r.height / 2);
    btn.style.transform = `translate3d(${clamp(dx * 0.22, 10)}px, ${clamp(dy * 0.22, 10)}px, 0)`;
    label.style.transform = `translate3d(${clamp(dx * 0.14, 6)}px, ${clamp(dy * 0.14, 6)}px, 0)`;
  };

  const reset = () => {
    btn.style.transform = "";
    label.style.transform = "";
  };

  btn.addEventListener("pointermove", onMove);
  btn.addEventListener("pointerleave", reset);
  return () => {
    btn.removeEventListener("pointermove", onMove);
    btn.removeEventListener("pointerleave", reset);
  };
}
```

Note: because `label` is inside `btn`, `0.22 + 0.14 = 0.36` total relative movement!

---

### 9. Velocity Tilt

Tilts a draggable card proportional to smoothed horizontal pointer velocity `vx`.

```ts
// Inside drag loop:
const now = performance.now();
const dt = Math.max(now - lastTime, 1);
const vx = (e.clientX - lastX) / dt; // px/ms
targetTilt = Math.max(-12, Math.min(12, vx * 10));
lastX = e.clientX;
lastTime = now;

// Inside rAF tick:
currentTilt += (targetTilt - currentTilt) * 0.22;
if (!dragging) targetTilt *= 0.84; // spring settle to 0
card.style.transform = `translate3d(${posX}px, ${posY}px, 0) rotate(${reduced ? 0 : currentTilt}deg)`;

if (dragging || Math.abs(currentTilt) > 0.05) {
  rafId = requestAnimationFrame(tick);
} else {
  currentTilt = 0;
  rafId = 0;
}
```

Use `transform-origin: 50% 20%` so the card swings naturally from its upper grip point.

---

### 10. Liquid Heart

Inline SVG heart outline serves as a `<clipPath>` over an animated rising wave `<path>`.

- Toggle ON: Wave rises from below the clip (`y = 28 → -4`) while translating horizontally across two sine crests, settling smoothly. Optional short `scale(1 → 1.16 → 1)` pop on the icon container.
- Toggle OFF: Fill drops back or fades cleanly; stroke stays crisp at all frames.
- Reduced motion: Immediately toggle solid fill color (`fill: currentColor`) with zero wave or scale animation.

```svg
<svg viewBox="0 0 24 24" width="28" height="28" aria-hidden="true">
  <defs>
    <clipPath id="mi-heart-clip">
      <path d="M12 20.4s-7.4-4.7-9.6-9C.9 8.2 2.9 4.5 6.8 4.5c2.1 0 3.7 1.1 5.2 2.9 1.5-1.8 3.1-2.9 5.2-2.9 3.9 0 5.9 3.7 4.4 6.9-2.2 4.3-9.6 9-9.6 9z" />
    </clipPath>
  </defs>
  <g clip-path="url(#mi-heart-clip)">
    <g class="mi-heart__liquid">
      <path class="mi-heart__wave" d="M-24 6 Q-18 2 -12 6 T0 6 T12 6 T24 6 T36 6 T48 6 V32 H-24 Z" fill="currentColor" />
    </g>
  </g>
  <path
    d="M12 20.4s-7.4-4.7-9.6-9C.9 8.2 2.9 4.5 6.8 4.5c2.1 0 3.7 1.1 5.2 2.9 1.5-1.8 3.1-2.9 5.2-2.9 3.9 0 5.9 3.7 4.4 6.9-2.2 4.3-9.6 9-9.6 9z"
    fill="none"
    stroke="currentColor"
    stroke-width="1.8"
    stroke-linejoin="round"
  />
</svg>
```

---

## Additional Core Recipes Across Categories 1–6

See [catalog.md](./catalog.md) for the complete 60-item checklist.

### Press Feedback (#5) & Card Lift on Hover (#49)

```css
.mi-pressable {
  min-height: var(--mi-touch-min);
  transition: transform var(--mi-duration-press) var(--mi-ease-out);
}
.mi-pressable:active {
  transform: scale(var(--mi-press-scale));
}

.mi-card-lift {
  transition:
    transform var(--mi-duration-fast) var(--mi-ease-out),
    box-shadow var(--mi-duration-fast) var(--mi-ease-out),
    border-color var(--mi-duration-fast) var(--mi-ease-out);
}
@media (hover: hover) and (pointer: fine) {
  .mi-card-lift:hover {
    transform: translateY(var(--mi-lift-y));
    box-shadow: 0 14px 32px rgba(0, 0, 0, 0.22);
  }
}
```

### Copy Button → "Copied" (#8)

```tsx
async function copyText(text: string, onState: (s: "idle" | "copied" | "error") => void) {
  try {
    await navigator.clipboard.writeText(text);
    onState("copied");
    window.setTimeout(() => onState("idle"), 1800);
  } catch {
    onState("error");
    window.setTimeout(() => onState("idle"), 2400);
  }
}
```

Always render the button with `aria-live="polite"` (or a separate sr-only live region) so screen readers hear `"Copied"`.

### Auto-Hiding Sticky Header (#14)

```ts
let lastY = window.scrollY;
window.addEventListener("scroll", () => {
  const y = window.scrollY;
  if (y < 80 || y < lastY) {
    header.dataset.hidden = "false";
  } else if (y - lastY > 6) {
    header.dataset.hidden = "true";
  }
  lastY = y;
}, { passive: true });
```

Keep header visible whenever it contains `:focus-within` so keyboard users never tab into an off-screen control.

### Persistent Floating Label (#23)

```css
.mi-field { position: relative; }
.mi-field__input::placeholder { color: transparent; }
.mi-field__label {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
  transition:
    top var(--mi-duration-fast) var(--mi-ease-out),
    font-size var(--mi-duration-fast) var(--mi-ease-out),
    transform var(--mi-duration-fast) var(--mi-ease-out);
}
.mi-field__input:focus + .mi-field__label,
.mi-field__input:not(:placeholder-shown) + .mi-field__label {
  top: -8px;
  font-size: 11px;
  transform: translateY(0);
}
```

### Gentle Shake on Invalid Submit (#30)

```css
@keyframes mi-shake {
  0%, 100% { transform: translateX(0); }
  20%, 60% { transform: translateX(-5px); }
  40%, 80% { transform: translateX(5px); }
}
.mi-invalid-shake {
  animation: mi-shake var(--mi-duration-shake) var(--mi-ease-out);
}
@media (prefers-reduced-motion: reduce) {
  .mi-invalid-shake { animation: none; }
}
```

Always pair with `firstInvalidEl.focus()` and an `aria-describedby` message explaining *how* to fix the error (#22).

### Undo Toast (#34)

- Apply reversible change immediately (optimistic update #32).
- Start a `5000–7000ms` auto-dismiss timer; pause on `pointerenter` and `focusin`, resume on leave.
- Render inside `role="status"` + `aria-live="polite"`; never steal keyboard focus abruptly.

### Smooth Accordion Expansion (#48)

```css
.mi-accordion__panel {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows var(--mi-duration-base) var(--mi-ease-out);
}
.mi-accordion[data-open="true"] .mi-accordion__panel {
  grid-template-rows: 1fr;
}
.mi-accordion__inner {
  overflow: hidden;
}
```

### Accessible Tooltip on Hover & Focus (#59)

```css
.mi-tooltip-wrap { position: relative; display: inline-flex; }
.mi-tooltip {
  position: absolute;
  bottom: calc(100% + 8px);
  left: 50%;
  transform: translateX(-50%) translateY(4px);
  opacity: 0;
  pointer-events: none;
  transition:
    opacity var(--mi-duration-fast) var(--mi-ease-out),
    transform var(--mi-duration-fast) var(--mi-ease-out);
}
.mi-tooltip-wrap:hover .mi-tooltip,
.mi-tooltip-wrap:focus-within .mi-tooltip {
  opacity: 1;
  transform: translateX(-50%) translateY(0);
}
```

Link trigger to tooltip with `aria-describedby` and hide on `Escape`.
