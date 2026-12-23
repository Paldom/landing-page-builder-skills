# Changelog

All notable changes to this repository's skills are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning: [SemVer](https://semver.org) on the plugin manifest
(breaking skill-interface change → major, new skill → minor, fix → patch).

## [Unreleased]

## [0.3.1] - 2026-12-23

### Changed
- Three skills now also load for short questions, not only for build requests. Measured live on
  8 unseen requests each (Claude Sonnet 5.6), missed before and after:
  `landing-page-accessibility` 7 and 1, `landing-page-structure` 5 and 0, `scroll-motion` 4 and 0.
  None of them loaded when it should not. A first wording for `scroll-motion` was rejected; that
  result is kept in its `evals/evidence.jsonl`.

## [0.3.0] - 2026-12-23

### Added
- `nextjs-landing-page`: how to refresh data with and without Cache Components. Projects
  made with `create-next-app` 16 have it on, and there `export const revalidate` stops
  the build.
- `landing-page-experimentation`: a sample-size formula with a table, and two files for
  a flicker-free test that were built and run on Next.js 16.5.
- `scroll-motion`: a scroll reveal to copy that stays visible without browser support
  and under reduced motion.
- `landing-page-accessibility`: the WCAG 2.2 rules a landing page breaks most easily.
  Sticky bars must not cover the focused element, and drag-only sliders need buttons.
- `ux-guardrails` finds more: `focus:outline-none`, `outline-hidden` and `outline: 0`,
  zoom blocked in a Next.js `viewport` export, and low contrast on Tailwind
  `--color-background` / `--color-foreground`.
- Test cases with automatic checks for all ten skills.

### Changed
- The README says who the skills are for, what each one gives you, and what they do
  not do.
- `scroll-motion`: Firefox has had CSS scroll-driven animations since version 159
  (October 2026). The fallback is still needed for older browsers.
- `ux-guardrails`: the Stop hook checks all changed files. It used to stop at 20.
- `web-vitals-and-seo` starts with LCP, the metric most sites fail, and no longer
  claims that Google takes hours to weeks to render a page.
- Six reviewer notes in the eval files that expected the outdated facts were corrected.
- skillskit 0.4 tooling: live evals against a real agent and stricter checks.
- Conversion statistics without a traceable source are gone from every skill. One of
  them, "57% of visitors never scroll", is a misquote of a study about viewing time.

### Fixed
- `nextjs-landing-page`: `priority` on `next/image` is deprecated since Next.js 16; the
  skill now uses `preload` and `fetchPriority`. `middleware.ts` is now `proxy.ts`. The
  explanation of Tailwind's `@theme inline` was the wrong way round.
- `landing-page-accessibility`: large text starts at 24px, or 18.66px bold. The skill
  said 18px and 14px, which let low-contrast text pass.
- `landing-page-accessibility`: the US deadlines for state and local government moved to
  April 26, 2027 and April 26, 2028. The EU act has no general grace period until 2030,
  and very small service companies are exempt.
- `scroll-motion`: Lenis does not break `position: sticky`; GSAP's core is 28 KB, not 9.
- `visual-design-system`: the `DESIGN.md` section order has ten sections, not eight, and
  its linter reports low contrast as a warning, not an error.
- `ux-guardrails`: seven unmodified shadcn/ui components were blocked as critical, and
  so was an `<img>` with an arrow function before its `alt`.
- `ux-guardrails`: the Stop hook passed without checking anything when the project was a
  subfolder of the repository, had no commit yet, or a file name had accents.
- `ux-guardrails`: `ignoreFiles` had no effect on single edits, a bare
  `ux-guardrails-ignore` comment did nothing, `.2s` was read as 2 seconds, some line
  numbers were one too low, and a mistyped path in CI counted as a pass.
  **The hook in your project is a copy:** install it again to get these fixes.

### Security
- `nextjs-landing-page` named React 19.2.1 and Next.js 16.0.7, 15.5.7 and 14.2.35 as safe.
  All of them have known critical or high-severity holes today. If you followed that
  advice, upgrade to the newest release of Next.js 16 or 15. The skill now looks up the
  newest supported release, and warns that a clean `npm audit` is not proof.

## [0.2.0] - 2026-08-31

### Added
- Adopted the current skillskit gate: executed trigger evals scoring every trigger
  prompt against every skill description (rank-1 routing accuracy 89.0%), a security
  scan over skill content and bundled scripts, ruff lint and format, README-shape
  validation, pre-commit hooks and a write-time lint hook.

### Changed
- Skill descriptions sharpened where the eval gate showed a sibling outranking a
  skill on its own trigger prompts, or a stated non-trigger matching better than any
  trigger. Fixes changed the scope boundary, not just the wording.

### Fixed
- Findings the new lint gate surfaced in this repo's own scripts, fixed at the
  source; where a rule was wrong for a line it is suppressed there with its reason.

### Added
- `ux-guardrails` — deterministic UX enforcement as Claude Code hooks: a
  zero-dependency Node lint (`ux_lint.mjs`, 20 rules with `--self-test`)
  checking spacing-scale drift, typography budgets, WCAG contrast on
  `--x`/`--x-foreground` token pairs (hex/rgb/hsl/oklch), and AI-slop tells;
  PostToolUse blocks criticals via stderr, Stop gates the session once
  (honors `stop_hook_active`), advisories inform without blocking.
- `landing-page-art-direction` — commits a page to a named direction before
  code (macrostructure, type personality, palette family, motion character),
  names the rejected AI default, writes the commitment into DESIGN.md, ships a
  numeric modern-minimalist spec, and keeps cross-project variety via an
  optional design log. Distilled from an 18-repo analysis of the top public
  design skills (impeccable, hallmark, taste-skill, ui-ux-pro-max, shadcn,
  vercel, emil-design-eng, …).

### Changed
- `visual-design-system` — enforcement now points at the shipped
  `ux-guardrails` hook; description narrowed so art-direction and hook
  triggers route to the new sibling skills.
- Repository scaffolded from the skills template.
- Eight landing-page skills authored from a verified research pack:
  - `landing-page-copywriting` — VoC-sourced conversion copy, no AI slop.
  - `landing-page-structure` — the page as one sequenced argument (hero, ordering, forms, CTA/proof placement).
  - `visual-design-system` — distinctive aesthetic budgets + DESIGN.md tokens + lint/visual/a11y enforcement.
  - `scroll-motion` — the CSS / GSAP / Motion tier-by-purpose stack, INP-safe and reduced-motion-aware.
  - `nextjs-landing-page` — App Router RSC boundaries, shadcn/Tailwind setup, metadata & CVE-2025-55182 gotchas.
  - `web-vitals-and-seo` — server-rendered HTML for crawlers/AI bots, Core Web Vitals, field-vs-lab, structured data.
  - `landing-page-accessibility` — WCAG 2.2 AA: semantic HTML over ARIA, contrast, focus, target size, forms, no overlays.
  - `landing-page-experimentation` — flicker-free server/edge A/B testing, sample-size discipline, bandit-vs-A/B, bot filtering.
- `docs/setup-prompt.md` — paste-ready orchestration prompt composing the eight skills into a full landing-page build.
