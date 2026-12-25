# UI Micro-Interactions — Reference Implementations

Reference code for the 10 signature patterns from the [Braxton Bruzzy findings](https://facebook.com/reel/2286968352177796/) (ordered by practical utility tier), plus core copy-paste recipes spanning Categories 1–6 of [catalog.md](./catalog.md). Examples use minimal React/TypeScript + CSS and consume tokens from [tokens.css](./tokens.css).

---

## Helper: Dynamic `prefers-reduced-motion` Hook

Listens to live OS preference changes (not just mount time) so animations stop immediately when the user enables Reduce Motion mid-session.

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

Replaces intrusive confirmation modals with a deliberate, cancelable press-and-hold gesture.

- **Duration:** `1000–1400ms` (default `--mi-duration-hold: 1200ms`); too short triggers accidents, too long feels broken.
- **Cancel triggers:** `pointerup`, `pointerleave`, `pointercancel`, `keyup`, `blur`, and unmount cleanup.
- **Pointer safety:** Start only on primary button (`e.button === 0`). Keep `onPointerLeave={cancel}` as a fallback when pointer capture is unavailable or lost.
- **Keyboard:** Hold `Space` or `Enter`; always ignore `event.repeat` so auto-repeat cannot restart the timer.
- **Reduced motion:** Keep the full hold duration and linear fill progress (safety behavior); disable any shake or bounce.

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
      // Component-local override; falls back to --mi-duration-hold from tokens.css.
      style={{ ["--mi-hold-ms" as string]: `${durationMs}ms` }}
      onPointerDown={(e) => {
        if (e.button !== 0) return;
        e.currentTarget.setPointerCapture?.(e.pointerId);
        start();
      }}
      onPointerUp={cancel}
      onPointerLeave={cancel}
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
  min-height: var(--mi-touch-min);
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
  /* Fast retract on early release; not tied to --mi-duration-hold. */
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

Stacks the skeleton placeholder and loaded content in the **exact same CSS Grid cell** so geometry never shifts (`CLS = 0`).

- **GPU rule:** Shimmer animates `transform: translateX()`, never `background-position`.
- **Accessibility:** Set `aria-busy="true"` while loading and `"false"` once loaded; keep skeleton decorative (`aria-hidden="true"`).
- **Reduced motion:** Stop the shimmer sweep (`animation: none`) and fade/swap without `translateY`.
- **Local vars:** `--skeleton-base` and `--skeleton-sheen` are component-level theme overrides with built-in fallbacks (not global tokens in `tokens.css`).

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

Single control transitions `idle → loading → done/error → idle` without shifting neighboring controls.

- **Layout stability:** Wrap inside a fixed/min-width container matching the idle button footprint (`min-height: var(--mi-touch-min)`).
- **Double-submit & ARIA:** Set `disabled` and `aria-busy="true"` while `state === "loading"`; expose `role="progressbar"` (`aria-valuemin="0"`, `aria-valuemax="100"`, `aria-valuenow` only when progress is real — omit for indeterminate). Announce `done`/`error` via `aria-live="polite"`.
- **Local var:** `--progress` is a unitless `0..1` fraction updated from real bytes/steps (defaults to `0`).
- **Reduced motion:** Keep shell at full `44px` height; render a flat progress fill + numeric `%` text.

```css
.mi-btn-prog {
  position: relative;
  min-width: 168px;
  height: var(--mi-touch-min);
  display: inline-grid;
  place-items: center;
}
.mi-btn-prog__shell {
  position: relative;
  overflow: hidden;
  width: 100%;
  height: var(--mi-touch-min);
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
    height: var(--mi-touch-min); /* no morph resize; keep clear label + inline fill */
  }
}
```

---

### 4. Origin-Aware Menu

Anchors `transform-origin` to the trigger so the menu unfolds visually from the control that opened it.

- **Start scale:** `--mi-menu-scale-from` (`0.92`, never `0`).
- **Timing:** Open `--mi-duration-fast` (`150ms`) ease-out; close `--mi-duration-instant` (`90ms`) ease-in.
- **Accessibility:** Wire `aria-expanded` and `aria-controls` on the trigger; close on `Escape` or outside click and restore focus to the trigger.
- **Reduced motion:** `tokens.css` sets `--mi-menu-scale-from: 1` while keeping `--mi-duration-instant` (`90ms`) so menus fade briefly with zero scale travel.
- **Local var:** `--mi-origin` is computed dynamically per open event (falls back to `top right`).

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

Call `setMenuOrigin(trigger, menu)` immediately before setting `data-open="true"` so viewport-flipped menus stay anchored accurately:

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

Switch knob elongates briefly mid-flight (`--mi-toggle-stretch: 1.28`), then settles back to a circle.

- **Accessibility:** `<button type="button" role="switch" aria-checked={checked}>` with visible label or `aria-label`; native `<button>` handles `Space`/`Enter` toggling. Keep clickable area `≥44px` tall via outer padding even when the visual track is `32px`.
- **Edge math:** Knob widens from `24px → 30px` (`+6px`) on `:active`. When checked, `translateX` shifts from `24px → 18px` (`24 - 6 = 18px`) so the right edge stays flush inside the track.
- **Brief taps:** To trigger squash on quick clicks as well as sustained presses, run a Web Animations API keyframe `scaleX: [1, 1.28, 1]` when `!prefersReducedMotion`.
- **Reduced motion:** Disable `:active` width stretch and keyframe squash; knob slides/snaps cleanly at `24px` width.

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
@media (prefers-reduced-motion: reduce) {
  .mi-toggle:active .mi-toggle__knob {
    width: 24px;
  }
  .mi-toggle[aria-checked="true"]:active .mi-toggle__knob {
    transform: translateX(24px);
  }
}
```

---

### 6. Tab Pill Glide

Asymmetric transition delays send the **leading edge** ahead (`--mi-pill-lead`: `220ms`, `0ms` delay) while the **trailing edge** catches up (`--mi-pill-trail`: `280ms`, `75ms` delay).

- **Accessibility:** Wrap in `role="tablist"` with `role="tab"`, `aria-selected`, and roving `tabindex` (`ArrowLeft`/`ArrowRight` move focus + selection).
- **Initial mount & resize:** Position the pill with `transition: none` on first mount and inside a `ResizeObserver` callback (restore transitions on the next `requestAnimationFrame`) so the pill never lags or flies in from `0`.
- **Reduced motion:** `tokens.css` collapses both `--mi-pill-lead` and `--mi-pill-trail` to `1ms linear 0ms`.
- **Local vars:** `--left-transition` and `--right-transition` are set dynamically by `updateTabPill`.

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

---

### 7. Search Expand

Unfolds an icon trigger into an input tray via CSS Grid `0fr → 1fr` (no hardcoded animated container widths).

- **Open:** Set `data-open="true"`, `aria-expanded="true"` on the icon button, and call `input.focus({ preventScroll: true })`.
- **Close:** Collapse on `Escape` or `blur` **only when** `input.value.trim() === ""` (if non-empty, keep user text until cleared or explicitly closed), and restore focus to the icon button.
- **Accessibility:** Label the icon button (`aria-label="Open search"`, `aria-controls="search-tray"`) and give the `<input>` a label or `aria-label="Search"`.
- **Reduced motion:** `--mi-duration-base` and `--mi-duration-fast` collapse to `1ms`, toggling tray visibility immediately while preserving focus behavior.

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

---

## Tier 3 — Delight & Polish (Gate Behind `prefers-reduced-motion: no-preference`)

### 8. Magnetic Button

Button body leans toward the cursor (`0.22×`, clamped `±10px`); inner label shifts an additional `0.14×` relative (clamped `±5px`) for `0.36×` / `±15px` combined depth — matching `--mi-magnetic-body-max: 10px` and `--mi-magnetic-label-max: 15px` in `tokens.css`.

- **Guard:** Fine pointers only (`(hover: hover) and (pointer: fine)`) AND not reduced motion.
- **Cleanup:** Reset transforms on `pointerleave` and `pointercancel`, and remove all listeners on unmount.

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
    label.style.transform = `translate3d(${clamp(dx * 0.14, 5)}px, ${clamp(dy * 0.14, 5)}px, 0)`;
  };

  const reset = () => {
    btn.style.transform = "";
    label.style.transform = "";
  };

  btn.addEventListener("pointermove", onMove);
  btn.addEventListener("pointerleave", reset);
  btn.addEventListener("pointercancel", reset);
  return () => {
    btn.removeEventListener("pointermove", onMove);
    btn.removeEventListener("pointerleave", reset);
    btn.removeEventListener("pointercancel", reset);
  };
}
```

---

### 9. Velocity Tilt

Tilts a draggable card proportional to smoothed horizontal pointer velocity `vx` (`px/ms`).

- **Pivot:** Set `transform-origin: 50% 20%` so the card swings naturally from its upper grip point.
- **Clamp & stop:** Clamp target tilt to `±12deg` (`--mi-tilt-max`), decay on release (`* 0.84`), and cancel `requestAnimationFrame` once `!dragging && Math.abs(currentTilt) <= 0.05`. Also call `cancelAnimationFrame(rafId)` on unmount.
- **Reduced motion:** Keep `rotate(0deg)` while allowing `translate3d` drag translation to work normally.

```ts
// Inside pointermove drag handler:
const now = performance.now();
const dt = Math.max(now - lastTime, 1);
const vx = (e.clientX - lastX) / dt; // px/ms
targetTilt = Math.max(-12, Math.min(12, vx * 10));
lastX = e.clientX;
lastTime = now;

// Inside rAF tick (posX, posY, dragging, reduced in component scope):
currentTilt += (targetTilt - currentTilt) * 0.22;
if (!dragging) targetTilt *= 0.84; // exponential settle toward 0deg
card.style.transform = `translate3d(${posX}px, ${posY}px, 0) rotate(${reduced ? 0 : currentTilt}deg)`;

if (dragging || Math.abs(currentTilt) > 0.05) {
  rafId = requestAnimationFrame(tick);
} else {
  currentTilt = 0;
  rafId = 0;
}
```

---

### 10. Liquid Heart

Inline SVG heart outline serves as a `<clipPath>` over an animated rising wave `<path>`.

- **Accessibility:** Wrap in `<button type="button" aria-pressed={liked} aria-label="Save to favorites">` with `aria-hidden="true"` on the `<svg>`.
- **Multiple instances:** Generate a unique `<clipPath id>` per mounted component (e.g., React `useId()`) so duplicate IDs never collide across cards.
- **Toggle ON:** Translate `.mi-heart__liquid` from `translateY(28px)` to `translateY(-4px)` while shifting `.mi-heart__wave` horizontally across two sine crests; keep outer stroke crisp at every frame.
- **Toggle OFF:** Drop or fade liquid fill cleanly.
- **Reduced motion:** Switch solid `fill: currentColor` instantly (`1ms`); zero wave rise, horizontal drift, or scale pop.

```svg
<svg viewBox="0 0 24 24" width="28" height="28" aria-hidden="true">
  <defs>
    <!-- Replace with a unique ID per instance (e.g. React useId()) when repeated -->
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

Pair these copy-paste helpers with the full 60-item checklist in [catalog.md](./catalog.md).

### Press Feedback (#5) & Card Lift on Hover (#49)

- Reduced motion collapses `--mi-press-scale` to `1` and `--mi-lift-y` to `0px`; pair with border/background contrast shifts so `:active` and `:hover` states remain clearly legible.

```css
.mi-pressable {
  min-height: var(--mi-touch-min);
  transition:
    transform var(--mi-duration-press) var(--mi-ease-out),
    background-color var(--mi-duration-press) var(--mi-ease-out);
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

Clears any pending reset timer before scheduling the next one so rapid double-clicks never clear `"Copied"` early. Render the status label inside `aria-live="polite"` (or a dedicated sr-only live region).

```ts
let copyTimer: number | null = null;

async function copyText(
  text: string,
  onState: (s: "idle" | "copied" | "error") => void
) {
  if (copyTimer !== null) window.clearTimeout(copyTimer);
  try {
    await navigator.clipboard.writeText(text);
    onState("copied");
    copyTimer = window.setTimeout(() => onState("idle"), 1800);
  } catch {
    onState("error");
    copyTimer = window.setTimeout(() => onState("idle"), 2400);
  }
}
```

### Auto-Hiding Sticky Header (#14)

Keeps the header visible while near the top (`<=80px`), scrolling upward, or whenever keyboard focus is inside (`:focus-within`) so Tab users never land on an off-screen control.

```ts
header.dataset.hidden = "false";
let lastY = Math.max(0, window.scrollY);

window.addEventListener(
  "scroll",
  () => {
    const y = Math.max(0, window.scrollY); // ignore iOS negative overscroll
    if (y <= 80 || y < lastY || header.matches(":focus-within")) {
      header.dataset.hidden = "false";
    } else if (y - lastY > 6) {
      header.dataset.hidden = "true";
    }
    lastY = y;
  },
  { passive: true }
);
```

### Persistent Floating Label (#23)

Requires `<label for="...">` paired with a **single-space** `placeholder=" "` so CSS `:placeholder-shown` detects empty vs. filled inputs reliably. Never remove the `<label>` in favor of placeholder text.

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

Always pair with `firstInvalidEl.focus()`, `aria-invalid="true"`, and an `aria-describedby` message explaining *how* to fix the error (#22). Remove `.mi-invalid-shake` on `animationend` so repeated invalid submits re-trigger cleanly.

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

### Undo Toast (#34)

- Apply reversible changes immediately (optimistic update #32).
- Auto-dismiss after `5000–8000ms` (default `6000ms`). On `pointerenter` or `focusin`, clear the timer and store `remainingMs`; on leave/blur, schedule a new timeout for `remainingMs`.
- Render inside `role="status"` + `aria-live="polite"` with a keyboard-focusable `"Undo"` button; never steal focus on show.

### Smooth Accordion Expansion (#48)

Pair with `<button aria-expanded="true|false" aria-controls="panel-id">` and set `inert` (or `hidden`) on collapsed panels so hidden controls stay out of the Tab order. Rotate the chevron icon `180deg` when open; under reduced motion, `--mi-duration-base: 1ms` snaps cleanly.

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

Give the tooltip `role="tooltip"` with a unique `id`, link the trigger via `aria-describedby`, and dismiss on `Escape` (toggle a `data-dismissed="true"` flag reset on `blur`/`pointerleave`) without stealing focus.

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
.mi-tooltip-wrap:hover .mi-tooltip:not([data-dismissed="true"]),
.mi-tooltip-wrap:has(:focus-visible) .mi-tooltip:not([data-dismissed="true"]) {
  opacity: 1;
  transform: translateX(-50%) translateY(0);
}
```
