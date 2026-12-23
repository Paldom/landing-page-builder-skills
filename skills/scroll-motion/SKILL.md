---
name: scroll-motion
description: Adds scroll-triggered animation and motion to a landing page with the right tier by purpose - native CSS scroll-driven animation, GSAP/ScrollTrigger, or Motion - protecting INP and honoring prefers-reduced-motion, and answers questions about it. Use when asked to add scroll animations, scrollytelling, reveals, a parallax effect, a pinned/scrubbed sequence or smooth scrolling, to fix janky motion, or to choose between CSS, GSAP and Motion for an effect, however short the question. Not for copy, layout, palette, or SEO.
---

# scroll-motion

Add motion that runs on the compositor thread, points toward the action, and
degrades gracefully — not a heavy JS library for a fade.

## The failure this fixes

Asked to "add scroll animation", a model reaches for the heaviest tool it knows —
Framer Motion for a decorative fade, Three.js for a hero — when a few lines of
native CSS would run for free on the compositor thread. It then animates
layout-triggering properties (`width`, `height`, `top`, `box-shadow`), forcing
every frame onto the main thread, which competes with interaction handling and
hurts INP and CLS on mid-range phones first. The second half of the scar is
narrative: it scroll-jacks and gates content behind a scroll "tunnel" with no exit
to pricing/CTA — in NN/g's tests that cost users control, attention and task
success — and it is an accessibility failure.

## When to use / when NOT to use

Use for any scroll/motion decision: reveals, parallax, progress bars,
pinned/scrubbed sequences, scrollytelling, smooth-scroll, and choosing between
CSS / GSAP / Motion.

Not for: the words (`landing-page-copywriting`), section order
(`landing-page-structure`), palette/type (`visual-design-system`), general
performance/SEO (`web-vitals-and-seo` — this skill owns motion's INP impact
specifically), or full WCAG work (`landing-page-accessibility` — this skill owns
the motion accessibility floor).

## Workflow

1. **Classify the animation by purpose, then pick the tier** (climb from the top;
   drop down only when the tier above structurally can't do it).

   | Need | Reach for | INP impact |
   |---|---|---|
   | Decorative reveals, fade/slide-in, progress bar, simple parallax, staggered grids | **Native CSS** `animation-timeline: scroll()` / `view()` | None (compositor thread) |
   | Pinned sections, scrubbed timelines, horizontal-in-vertical, SVG path | **GSAP + ScrollTrigger** (via `@gsap/react` `useGSAP()`) | Low if optimized |
   | React component state, gestures, layout animation, `AnimatePresence` exits | **Motion** (`npm i motion`, import from `motion/react`; formerly Framer Motion) | Higher; use `LazyMotion` |
   | Immersive 3D scroll scenes (brand/premium only) | **react-three-fiber**, sparingly | High; prefer pre-rendered sequences |

   Hybrid stacking all tiers on one page is the normal professional pattern.

2. **Keep it compositor-safe.** Animate only `transform`, `opacity`, `filter`.
   Compositor eligibility is all-or-nothing per `@keyframes` block — one
   layout-triggering property drops the whole animation to the main thread.
3. **Handle the CSS gotchas.** Declare `animation-timeline` **after** the
   `animation` shorthand (the shorthand resets it); `animation-fill-mode: both` is
   mandatory (or reveals flicker back to their start state); `scroll()` tracks
   container progress, `view()` tracks one element through the viewport; wrap in
   `@supports (animation-timeline: scroll())` with a static, fully-visible
   fallback (Firefox only has it since 159, October 2026; Safari since 26). A
   reveal to copy: `references/motion-stack.md`.
4. **Gate motion for accessibility.** `prefers-reduced-motion` is the floor, not
   sufficient — reduce (swap displacement for an opacity cross-fade), don't
   delete; reveal content must be structurally present regardless of animation;
   auto-play >5s needs a pause control (WCAG 2.2.2). Full rules:
   `references/motion-stack.md`.
5. **Never gate content.** Motion points *toward* the action; keep visible exit
   points and CTAs; never scroll-jack. Cap scrollytelling at ~5 scenes / 2-3 min,
   and apply the litmus test: if removing the scroll-link still reads fine as a
   static page, it was decoration, not scrollytelling — write the narrative in
   prose first.

## The rules

- **Purpose picks the tier, not what's already imported.** A simple reveal in
  Framer Motion is the canonical waste.
- **Only `transform` / `opacity` / `filter`** animate cheaply; everything else
  triggers layout/paint every frame.
- **`animation-fill-mode: both`** on every scroll reveal.
- **`@supports` fallback** because support is new in Firefox and Safari;
  unsupported browsers render the final visible state, never a hidden one.
- **Lenis only when one loop must drive GSAP, WebGL and scroll together.** Current
  Lenis moves the browser's own scroll, so `position: sticky` keeps working and it
  switches smoothing off under `prefers-reduced-motion`. What still breaks: CSS
  `scroll-snap`, and anchor links unless `anchors: true`. Run it on the page
  (`<ReactLenis root>` from `lenis/react`), not on a wrapper `div`. For CSS
  reveals alone, leave it out.
- **GSAP is free** for commercial use since April 2025, plugins included — it is
  *not* MIT: the standard license bars using it in a no-code animation builder
  that competes with Webflow. `useGSAP()` auto-cleans tweens on unmount.
- **In Next.js/RSC**, JS animation libraries force a contagious `"use client"`
  boundary — push it to the leaf; CSS scroll-driven animation forces none (another
  reason to default to it). Boundary mechanics live in `nextjs-landing-page`.

## Output

Motion implemented at the lowest-cost tier that fits the purpose, animating only
compositor-safe properties, with `@supports` fallbacks and reduced-motion gating,
no scroll-jacking, and any browser-support claim checked against caniuse.

## References

- `references/motion-stack.md` - the full tiered decision, CSS gotchas, the
  accessibility floor, per-library reduced-motion hooks, GSAP pin pitfalls, and
  the fact ledger (stable vs drift-prone vs unverifiable).
