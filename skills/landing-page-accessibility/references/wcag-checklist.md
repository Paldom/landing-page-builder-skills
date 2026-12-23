# WCAG 2.2 AA Checklist for Landing Pages

Reference for `landing-page-accessibility`. Target **WCAG 2.2 AA**: it contains
2.1 AA, which most laws still cite (only 4.1.1 Parsing was dropped). WCAG 3.0 is a
draft, not a compliance target.

**Contents:** [Semantics & ARIA](#semantics--aria) · [Contrast & focus](#contrast--focus) ·
[Targets & forms](#targets--forms) · [Keyboard, alt, motion](#keyboard-alt-motion) ·
[Verification & overlays](#verification--overlays) · [Legal drivers](#legal-drivers-version-gate) ·
[Fact ledger](#fact-ledger) · [Sources](#sources)

## Semantics & ARIA

- Native semantic HTML before ARIA: `<button>`, `<a href>`, `<nav>`, `<main>`,
  `<header>`, `<footer>`, `<ul>`, `<label for>`.
- **"No ARIA is better than bad ARIA"** (W3C Authoring Practices). Pages with ARIA
  average *more* detected errors (59.1 against 42 per home page, WebAIM Million
  2026; a correlation) partly because `<div role="button">` skips the free keyboard/focus/
  state of `<button>`. Use ARIA only where no native element fits: live regions
  (`aria-live`), custom tabs/accordions/dialogs (follow the ARIA APG patterns),
  `aria-label` on icon-only controls.
- Don't put `aria-label` on an element that already has visible text — it
  overrides it.
- One `<h1>`; sequential H2/H3 with no skipped levels (screen-reader users
  navigate by heading).

## Contrast & focus

- Contrast: **4.5:1** normal text, **3:1** large text and non-text UI (icons, input
  borders, focus rings, chart strokes). **Large means 18 *point* or 14 *point*
  bold: 24px, or 18.66px bold.** An 18px paragraph needs 4.5:1.
- Visible focus: use `:focus-visible`; never `outline: none` without a
  replacement; the ring must clear **3:1** against adjacent colors (the
  shadcn/default subtle ring commonly fails this).
- **2.4.11 Focus Not Obscured (new in 2.2):** the focused element must not be fully
  hidden by a sticky header, sticky CTA, cookie bar or chat bubble. Landing pages
  have all four. Reserve the space:
  `html { scroll-padding-block: 5rem 6rem; }` (header height, bottom bar height),
  then Tab through the page to check.

## Targets & forms

- **Target size 2.5.8:** minimum **24x24 CSS px** (the interactive hit area, not
  the visible glyph — padding counts); 44x44 recommended for real touch. Exception:
  undersized targets pass if a 24px circle centered on each doesn't intersect
  another; inline text links are exempt.
- Every input has a real associated `<label>` — a placeholder is **not** a label.
  Hints via `aria-describedby`.
- Errors: in **text**, **inline near the field**, AND **summarized in a linked
  `role="alert"` region** with focus moved to it on submit. Field-level-only errors
  are a top audit failure.
- Mark **optional** fields (don't rely on color for required). WCAG 2.2 adds
  **3.3.7 Redundant Entry** (don't re-ask in step 3 what step 1 already asked) and
  **3.3.8 Accessible Authentication** (no puzzle or retype-this-code test at login;
  let password managers fill and paste work). It covers existing users logging in,
  not sign-up or lead forms, and at AA it allows "pick the images with a bus". A
  honeypot or invisible check is still the better choice on every form.
- **2.5.7 Dragging Movements (new in 2.2):** a carousel, before/after slider or
  price slider that works by dragging also needs buttons or an input.

## Keyboard, alt, motion

- Tab through the whole page: logical order matching the DOM, no traps; provide a
  skip-to-content link.
- Alt text: meaningful description for content images, `alt=""` for decorative; no
  "image of…" prefixes, no AI filler.
- Honor `prefers-reduced-motion` — **reduce** (swap movement for opacity), don't
  delete all feedback. Separately, **2.2.2** requires pause/stop for anything
  auto-playing or looping over 5s; reduced-motion alone doesn't satisfy it.
  (Motion implementation is `scroll-motion`.)
- **1.4.10 Reflow and 1.4.4 Resize:** no horizontal scrolling at 320 CSS px, text
  usable at 200%, zoom never disabled in the viewport tag. `lang` set on `<html>`.
- Plain-language copy aids cognitive access and scanning (wording is
  `landing-page-copywriting`).

## Verification & overlays

- **axe-core / Lighthouse a11y are a floor, roughly 30-40% of the barriers.** In
  GOV.UK's test of 143 planted barriers the best single tool found about 40%, and
  29% were missed by all ten. Deque reports 57% for axe, counted by number of
  issues, not kinds. A 100/100 is a temperature check. They can't judge whether alt
  text is meaningful, focus order logical, or an error message helpful.
- **Mandatory manual pass:** one keyboard-only walkthrough + one screen-reader
  spot check (NVDA/VoiceOver). Manual testing routinely finds far more than
  automated alone. Gate axe-core/Pa11y/Lighthouse CI so regressions fail the
  build — but treat the gate as the floor.
- **No overlay widgets:** they patch the rendered page and leave the code as it is,
  can interfere with real assistive tech, and do not make a site compliant. The
  FTC's 2025 order against accessiBe (USD 1 million) bars it from claiming its
  automated product makes sites WCAG-conformant without evidence.
- The accessibility tree is the shared machine-readable substrate for screen
  readers, crawlers, and AI agents — semantic HTML doubles as SEO/GEO
  infrastructure, but this is a byproduct, *not* a confirmed Google ranking
  factor. Don't ARIA-stuff for agents.

## Legal drivers (version-gate)

Checked December 23, 2026. Dates and cited WCAG versions move — **verify before
repeating**, and this is not legal advice:

- **EU — European Accessibility Act (EAA):** applies since **June 28, 2025** to
  e-commerce, banking and other listed consumer services sold into the EU.
  **Microenterprises that provide services are exempt** (under 10 staff and at most
  EUR 2 million turnover or balance sheet). The 2030 date is not a general grace
  period: it covers service contracts agreed before June 28, 2025 and products
  already in use to deliver a service, not a website you change today.
  "E-commerce" means online services with a view to a *consumer* contract, so a
  consumer checkout or sign-up is in scope; for a B2B lead page, ask a lawyer.
- **EU standard:** EN 301 549. The version in force under the public-sector
  directive, V3.2.1, points at WCAG 2.1 AA. V4.1.1 (September 2026) moves to WCAG
  2.2; check whether the EU Official Journal cites it yet.
- **US — ADA Title II** (state and local government): WCAG 2.1 AA by **April 26,
  2027** for populations of 50,000 or more, and **April 26, 2028** for smaller ones
  and special districts. An interim final rule of April 20, 2026 moved both by a
  year. Private businesses fall under Title III, which names no WCAG version;
  lawsuits and settlements use WCAG as the benchmark.

## Fact ledger

- **STABLE:** semantic-HTML-first / first rule of ARIA; contrast 4.5:1 & 3:1 with
  large = 24px or 18.66px bold; target size 24x24 min / 44x44 recommended; the
  2.2 additions above; automated tools find a minority of barriers; no overlays;
  manual keyboard + screen-reader testing required.
- **DRIFT-PRONE (version-gate):** every date and WCAG version in the legal section;
  WebAIM Million figures (yearly; in 2026, 95.9% of home pages had automatically
  detectable failures); Lighthouse "Agentic Browsing".
- **Do not quote** conversion gains from accessibility, or lawsuit counts from
  vendor blogs: no traceable source.

## Sources

- W3C WCAG 2.2: https://www.w3.org/TR/WCAG22/
- W3C — Understanding 2.5.8 Target Size (Minimum): https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- W3C — Understanding 2.4.11 Focus Not Obscured: https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html
- MDN — ARIA (the "first rule"): https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA
- MDN — HTML: a good basis for accessibility: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML
- WebAIM Million (ARIA-misuse dataset): https://webaim.org/projects/million/
- W3C ARIA Authoring Practices Guide ("No ARIA is better than bad ARIA"): https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/
- GOV.UK — testing the testing tools: https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/
- Deque — the 57% study: https://www.deque.com/blog/automated-testing-study-identifies-57-percent-of-digital-accessibility-issues/
- FTC — accessiBe final order: https://www.ftc.gov/news-events/news/press-releases/2025/04/ftc-approves-final-order-requiring-accessibe-pay-1-million
- ADA.gov — Title II Web Rule: https://www.ada.gov/resources/2024-03-08-web-rule/
- EU EAA (Directive 2019/882, see Articles 3(23), 4(5) and 32): https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32019L0882
- EN 301 549 versions: https://www.etsi.org/deliver/etsi_en/301500_301599/301549/
