# The Scroll-Motion Stack

Reference for `scroll-motion`. Choose by animation *purpose*; protect INP; honor
reduced motion.

**Contents:** [Tiered decision](#tiered-decision) · [A CSS reveal to copy](#a-css-reveal-to-copy) · [CSS gotchas](#css-gotchas) ·
[GSAP pitfalls](#gsap-pitfalls) · [Accessibility floor](#accessibility-floor) ·
[Fact ledger](#fact-ledger) · [Sources](#sources)

## Tiered decision

```
needs pinning / multi-element scrub / SVG path?  -> GSAP + ScrollTrigger
React component state / gesture / exit transition? -> Motion
immersive 3D as the differentiator?              -> react-three-fiber (+ fallback)
else (reveal / progress / parallax)              -> CSS animation-timeline
```

| Need | Tool | JS, gzip | INP |
|---|---|---|---|
| Decorative reveals, fade/slide, progress bar, simple parallax, staggered grids | Native CSS `scroll()`/`view()` | 0 KB | None (compositor) |
| Pinned sections, scrubbed timelines, horizontal-in-vertical, SVG path/DrawSVG | GSAP + ScrollTrigger | 28 KB core, 45 KB with ScrollTrigger (3.15) | Low if optimized |
| React state, gestures, layout animation, `AnimatePresence` | Motion (`motion/react`) | ~33 KB; ~5 KB at first load with `m` + `LazyMotion`, then 24-38 KB later | Higher; `LazyMotion` trims it |
| Immersive 3D scroll scenes (premium only) | react-three-fiber | Heaviest (WebGL) | High; prefer pre-rendered image sequences |

Stacking all four on one page is normal, not a compromise: CSS for cheap
high-frequency effects, GSAP for one or two hero sequences, Motion for the
surrounding UI.

## A CSS reveal to copy

```css
@keyframes rise {
  from { opacity: 0; transform: translateY(12px); }
}
/* The visible state is the default: no support or reduced motion = static page. */
@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .reveal {
      animation: rise linear both;
      animation-timeline: view(); /* after the shorthand, which resets it */
      animation-range: entry 10% entry 80%;
    }
  }
}
```

Keep `.reveal` off the LCP hero: an element that starts at `opacity: 0` is painted
late. No duration is needed: a scroll timeline sets its own.

## CSS gotchas

- **`animation-timeline` goes after `animation`.** It is a reset-only part of the
  shorthand, so a later `animation:` line (or a utility class that sets it)
  silently turns the reveal back into a time-based one.
- **Animate only `transform`, `opacity`, `filter`.** Never `width`/`height`/`top`/
  `left`/`box-shadow` — layout/paint every frame defeats the whole point.
- **Compositor eligibility is all-or-nothing per `@keyframes` block.** One
  layout-triggering property drops the entire animation to the main thread. Split
  mixed animations into separate keyframes on separate timelines.
- **`animation-fill-mode: both` is mandatory** — without it, revealed elements
  snap back to their pre-animation state (the #1 "why does my reveal flicker" bug).
- **`scroll()` vs `view()`:** `scroll()` tracks a container's total scroll progress
  (progress bars, sticky-header transforms); `view()` tracks one element's transit
  through the viewport (per-element reveals) via `animation-range: entry/cover/exit`.
- **Scroll-*triggered* vs scroll-*driven*:** `animation-trigger` (Chrome and Edge
  146+, no Firefox or Safari yet) fires a time-based animation at a scroll
  threshold (a declarative `IntersectionObserver` replacement, e.g. sticky-nav
  color change) — distinct from continuously scrubbed scroll-*driven* animation.
- **`@supports (animation-timeline: scroll())` fallback is required.** All engines
  have it only since October 27 2026 (Chrome 115, Safari 26, Firefox 159), so many
  installed browsers do not. They must render content in its final visible state,
  never hidden.

## GSAP pitfalls

- GSAP is **free for commercial use**, all plugins included since April 2025, under
  its **own standard license — not MIT.** Any website or app may use it, also one
  written by an AI tool. Prohibited: shipping it inside a no-code visual animation
  builder that competes with Webflow.
- **`pin: true`** switches the element to `position: fixed` and pads its wrapper so
  the content below waits. A `transform` or `will-change` on any ancestor breaks
  it; mobile dynamic viewport height + late fonts desync it (call
  `ScrollTrigger.refresh()` after fonts load). Prefer `scrub` without `pin` when a full-viewport takeover isn't
  essential.
- In React, use `useGSAP({ scope })` for auto-cleanup, or manually
  `ScrollTrigger.getAll().forEach(t => t.kill())` on unmount to avoid leaks.

## Accessibility floor

`prefers-reduced-motion` is the floor, **not** sufficient on its own:

- The **View Transitions API does NOT auto-respect** the preference — gate
  `document.startViewTransition()` explicitly, and put `@view-transition` for page
  loads inside the media query. Both work in all three engines (cross-page since
  Firefox 162, December 2026).
- **Scroll-linked (scrubbed) motion carries vestibular risk** because movement
  couples to a physical gesture. Parallax/zoom on primary content are top
  offenders.
- **Reveal content must be structurally present regardless of animation** —
  compositor animations give assistive tech no signal; content that only appears
  via animation is invisible when animation is off. Wire focus/`aria-live`
  manually.
- **Reduce, don't delete:** swap displacement for an opacity cross-fade; consider
  a `--motion-scale-factor` token. Reset **both** `animation` and
  `animation-timeline` in the reduced-motion block, or scroll motion still fires.
- **WCAG 2.2.2 (Pause/Stop/Hide):** anything auto-playing over 5s needs a control.
- Per-tool hooks: **Motion** → `useReducedMotion()` or
  `<MotionConfig reducedMotion="user">`; **GSAP** → `gsap.matchMedia()` /
  `window.matchMedia('(prefers-reduced-motion: reduce)')`; **Tailwind** →
  `motion-safe:` / `motion-reduce:`.

## Fact ledger

- **STABLE:** animate only transform/opacity/filter; the purpose-based tiering and
  hybrid-stack norm; `animation-fill-mode: both`; timeline after the shorthand;
  `scroll()` vs `view()`; GSAP free under its own license with `useGSAP()` cleanup;
  Framer Motion is now `motion`; scroll-jacking is an anti-pattern; the ~5-scene
  cap and narrative-first rule (house rules, not measurements).
- **DRIFT-PRONE (checked December 2026, verify on caniuse):** global support share
  of `animation-timeline`; `animation-trigger` outside Chromium; library sizes and
  major versions (`motion` 15, `gsap` 3.15, `lenis` 1.3).
- **Do not quote** milliseconds of INP per library, or engagement and conversion
  lifts from scroll animation: no traceable source. Measure the page in hand.

## Sources

- Chrome for Developers — NRK scroll-driven case study: https://developer.chrome.com/blog/nrk-casestudy
- MDN — CSS scroll-driven animations: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations
- WebKit — scroll-driven animations with just CSS: https://webkit.org/blog/17101/a-guide-to-scroll-driven-animations-with-just-css/
- NN/g — scroll-jacking 101: https://www.nngroup.com/articles/scrolljacking-101/
- GSAP — ScrollTrigger / React / accessibility: https://gsap.com/docs/v3/Plugins/ScrollTrigger/ · https://gsap.com/resources/React/ · license: https://gsap.com/community/standard-license/
- MDN — `animation-timeline` (shorthand reset): https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-timeline
- Motion — scroll animations: https://motion.dev/docs/react-scroll-animations · bundle size: https://motion.dev/docs/react-reduce-bundle-size
- Lenis (limitations, reduced motion): https://github.com/darkroomengineering/lenis
- Support check: https://caniuse.com/mdn-css_properties_animation-timeline
