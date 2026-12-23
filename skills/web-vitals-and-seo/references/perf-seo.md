# Performance & SEO Engineering

Reference for `web-vitals-and-seo`. The server-rendered HTML is the single
substrate that search, AI answer engines, and assistive tech all read.

**Contents:** [Rendering & CWV](#rendering--cwv) · [Third-party scripts](#third-party-scripts) ·
[On-page SEO & structured data](#on-page-seo--structured-data) · [AI crawlers & GEO](#ai-crawlers--geo) ·
[Fact ledger](#fact-ledger) · [Sources](#sources)

## Rendering & CWV

- **Initial server HTML carries everything rankable:** body copy, headings,
  title/description, canonical, hreflang, JSON-LD. SSG default; ISR for periodic
  freshness; SSR for per-user; CSR only for auth'd dashboards.
- **LCP element discoverable in initial HTML** — never client-rendered, never
  lazy-loaded.
- **Thresholds at p75:** LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1. **INP replaced FID,
  March 2024** — it reports the slowest interaction of a visit (one in 50 is
  ignored as an outlier). **LCP is the metric most sites fail:** in the November
  2026 CrUX data 70.1% of origins had good LCP, 82.0% good CLS, 85.2% good INP and
  57.5% passed all three. Weak CPUs run the same hydration far slower, so test on
  a real mid-range Android phone.
- **LCP order of work:** image in the HTML, not lazy, `fetchpriority="high"`, right
  size, then server response time, then render-blocking CSS and fonts. An element
  that starts at `opacity: 0` does not count until it is visible, so do not fade
  the hero in.
- **Workflow: field is truth, lab is diagnostic.** CrUX (Search Console / PSI
  field) = what Google sees → RUM (`web-vitals`) = why/which segments →
  Lighthouse/DevTools = how to fix. Gate CI on **TBT** (the lab proxy for INP — a
  lab run can't generate a real interaction) plus numeric LCP/CLS budgets; treat
  the Lighthouse score as a regression detector, not a KPI.
- **Verify the raw response:** `curl -A "GPTBot" <url>` and "View Source" — the
  rendered DOM in DevTools can disagree with what gets indexed.

## Third-party scripts

The usual INP problem on a landing page — main-thread work no clean app code
offsets. **Move, don't delete:**

- **Server-side tagging (sGTM / Cloudflare Zaraz):** move Meta CAPI, GA4, Ads
  pixels into a server container — removes the JS from the browser and preserves
  attribution under ITP.
- **Edge A/B testing:** choose the variant at the CDN edge (Cloudflare Workers,
  Next.js `proxy.ts`, called `middleware.ts` before Next 16) so the correct HTML
  ships first — eliminates the client-side **anti-flicker snippet** that hides the
  body and inflates LCP/CLS.
  (Test *design* is `landing-page-experimentation`.)
- **Defer / idle-load** chat and heatmaps via `requestIdleCallback` or post-`load`
  — never synchronous in `<head>`. Trade-off: deferring risks attribution loss if
  users bounce first.
- **Partytown** (`@qwik.dev/partytown`; the old `@builder.io` package is
  deprecated): relocates scripts to a web worker; effective for analytics,
  **breaks on scripts needing synchronous DOM access**.

## On-page SEO & structured data

- Title under ~60 characters (keyword near front) and description under ~155:
  Google sets no limit, it truncates to the device width. One H1 + semantic
  heading hierarchy. **Canonical in the HTML**: Google can pick up a JS-injected
  one, but only after rendering, and a JS value that differs from the HTML one is
  a conflict.
- **JSON-LD server-rendered and matching visible content exactly** — schema for
  content not on the page is a guideline violation, and JS-injected schema is
  invisible to AI crawlers. Types with a Google result feature that fit a landing
  page: `Organization`, `Product`, `SoftwareApplication`, `LocalBusiness`,
  `BreadcrumbList`, `VideoObject`. `Service` is valid schema.org but earns no
  result feature.
- **Escape `<` in JSON-LD.** `JSON.stringify` does not, so a review or CMS field
  containing `</script>` closes the tag and runs (XSS):

  ```tsx
  <script
    type="application/ld+json"
    dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd).replace(/</g, "\\u003c") }}
  />
  ```

- **FAQ rich results stopped on May 7, 2026**, and Google removed their
  documentation in June. (HowTo went earlier.) `FAQPage` JSON-LD is still valid
  schema.org and harmless, so there is no need to rip it out — and no reason to add it for
  Google. Check Google's structured-data gallery before promising any rich result.
- **Structured data is not required for ranking or for Google's AI features**, says
  Google; its use is eligibility for rich results.

## AI crawlers & GEO

- GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Meta and ByteDance crawlers
  fetch JavaScript but **do not execute it** (Vercel/MERJ log study, December
  2024). Google's Gemini uses Googlebot's renderer and Applebot renders too. So
  GEO/AEO is not a separate implementation, it is the same server-HTML discipline.
- **Googlebot renders almost everything, and usually fast.** Google says a page
  waits "a few seconds, but it can take longer"; Vercel and MERJ measured a median of
  10 seconds on nextjs.org, about 3 hours at p90 and 18 hours at p99. The risk of
  client-rendered copy is script errors, blocked files and the other crawlers, not
  weeks of delay.
- **Googlebot reads the first 2 MB** of an HTML file. Inlined images and data blobs
  can push copy past that.
- **`llms.txt`: Google Search ignores it**, in both directions, and says so. Create
  one only for a tool you know reads it. Lighthouse has an experimental "Agentic
  Browsing" category that checks for it and for WebMCP; it has no 0-100 score and
  is not a ranking signal.

## Fact ledger

- **STABLE:** content/metadata/schema in initial server HTML; CWV thresholds
  LCP≤2.5s/INP≤200ms/CLS≤0.1 at p75; field (CrUX) > lab (Lighthouse); LCP is the
  metric most sites fail; move third-party scripts to sGTM/edge/defer.
- **DRIFT-PRONE (checked December 2026, link a verify URL):** which rich results
  exist; which AI crawlers render; the 2 MB limit; Lighthouse "Agentic Browsing"
  and WebMCP; CrUX plans to count soft navigations from May 2027; EAA/ADA dates
  (see `landing-page-accessibility`).
- **Do not quote** framework pass-rate comparisons or a revenue lift per 100 ms:
  they come from single sites or have no traceable source.

## Sources

- web.dev — INP: https://web.dev/articles/inp · Core Web Vitals: https://web.dev/articles/vitals
- Google Search Central — Core Web Vitals: https://developers.google.com/search/docs/appearance/core-web-vitals
- CrUX release notes (monthly pass rates): https://developer.chrome.com/docs/crux/release-notes
- Google Search Central — structured data gallery: https://developers.google.com/search/docs/appearance/structured-data/search-gallery · changelog (FAQ removal): https://developers.google.com/search/updates
- Google Search Central — JavaScript SEO: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics · AI features and `llms.txt`: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide · Googlebot limits: https://developers.google.com/search/docs/crawling-indexing/googlebot
- Vercel/MERJ — AI crawlers: https://vercel.com/blog/the-rise-of-the-ai-crawler · Google rendering delay: https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process
- Next.js — JSON-LD escaping: https://nextjs.org/docs/app/guides/json-ld
- Vercel — how Core Web Vitals affect SEO: https://vercel.com/blog/how-core-web-vitals-affect-seo
- DebugBear — lab vs field data: https://www.debugbear.com/blog/lighthouse-lab-data-not-matching-field-data
- Philip Walton — performant A/B testing at the edge: https://philipwalton.com/articles/performant-a-b-testing-with-cloudflare-workers/
- Simo Ahava — server-side tagging: https://www.simoahava.com/analytics/server-side-tagging-google-tag-manager/
