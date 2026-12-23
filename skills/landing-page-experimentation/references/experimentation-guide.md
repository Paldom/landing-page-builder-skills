# Landing Page Experimentation Guide

Reference for `landing-page-experimentation`. Lift percentages in blog posts come
from single tests that won; most tests do not. **Plan with your own baseline, never
with somebody else's lift.**

**Contents:** [Server/edge assignment](#serveredge-assignment) ·
[Sample size & significance](#sample-size--significance) · [A/B vs bandit](#ab-vs-bandit) ·
[Bot filtering](#bot-filtering) · [Instrumentation](#instrumentation) ·
[Tooling (version-gate)](#tooling-version-gate) · [Fact ledger](#fact-ledger) · [Sources](#sources)

## Server/edge assignment

- **Assign the variant server-side / at the edge** (Next.js `proxy.ts`, Cloudflare
  Workers) and render the correct HTML before it ships. No client-side DOM swap,
  no anti-flicker snippet — zero flicker, no hydration mismatch, neutral-to-positive
  CWV.
- **Persist assignment in a cookie** (anonymous ID) so the same visitor always
  sees the same variant.
- **Log exposure server-side, at assignment time** — not in a later client
  `useEffect`: ad-blockers and privacy settings drop part of the client events.
- **Precompute pattern:** don't call `cookies()`/`headers()` in a root layout
  (forces whole-app dynamic rendering, kills CDN caching; with `cacheComponents` the
  build stops instead). Resolve the variant in the proxy and encode it into a hidden
  URL segment so each variant pre-renders statically.
- **Join exposure and conversion on the same key** (`experiment_key`, `variant`,
  `subject_id`, `exposure_id`) so lift computes cleanly and dedupes.
- **Search engines:** never serve Googlebot a different page than people get
  (cloaking). Googlebot sends no cookies, so it gets a random variant; put
  `rel="canonical"` to the original URL on each variant, and remove the test when it
  is over.

Two files, checked with Next.js 16.5 (on 15 and older the first one is
`middleware.ts` with a function named `middleware`):

```ts
// proxy.ts
import { NextResponse, type NextFetchEvent, type NextRequest } from "next/server";

const COOKIE = "exp_hero";
const VARIANTS = ["control", "outcome"];

export function proxy(req: NextRequest, event: NextFetchEvent) {
  const seen = req.cookies.get(COOKIE)?.value;
  const variant = VARIANTS.find((v) => v === seen)
    ?? VARIANTS[Math.floor(Math.random() * VARIANTS.length)];
  const res = NextResponse.rewrite(new URL(`/v/${variant}`, req.url));
  if (variant !== seen) {
    res.cookies.set(COOKIE, variant, { maxAge: 60 * 60 * 24 * 90, sameSite: "lax" });
  }
  event.waitUntil(logExposure(req, variant)); // your analytics call; drop known bot UAs here
  return res;
}

export const config = {
  matcher: [{
    source: "/",
    missing: [ // a prefetch is not an exposure
      { type: "header", key: "next-router-prefetch" },
      { type: "header", key: "purpose", value: "prefetch" },
    ],
  }],
};
```

```tsx
// app/v/[variant]/page.tsx - both variants are static files on the CDN
import type { Metadata } from "next";
import { notFound } from "next/navigation";

const HEADLINES: Record<string, string> = {
  control: "Close your books in 20 minutes",
  outcome: "Reconcile 400 invoices before lunch",
};
export const metadata: Metadata = { alternates: { canonical: "https://example.com/" } };
export const generateStaticParams = () => Object.keys(HEADLINES).map((variant) => ({ variant }));

export default async function Page({ params }: PageProps<"/v/[variant]">) {
  const headline = HEADLINES[(await params).variant];
  if (!headline) notFound();
  return <main><h1>{headline}</h1></main>;
}
```

An experiment cookie is stored on the visitor's device: in the EU check whether it
needs consent before you set it.

## Sample size & significance

- **Compute it.** With baseline rate `p` and the smallest relative lift worth
  shipping (80% power, 5% significance):

  **visitors per variant ≈ 16 × (1 − p) / (p × lift²)**

  | Relative lift to detect | Conversions per variant | Visitors per variant at a 3% baseline |
  |---|---|---|
  | 30% | ~175 (use the 300 floor) | ~5,700 |
  | 20% | ~390 | ~12,900 |
  | 10% | ~1,550 | ~51,700 |
  | 5% | ~6,200 | ~207,000 |

  Divide by the weekly visitors per variant. If that is more weeks than you can
  leave the page alone, test something bolder or do not test.
- **~300+ conversions/variant** is a floor for any conclusion, not a target.
- Run **≥2 weeks** covering multiple weekday+weekend cycles to average out
  day-of-week and novelty effects.
- Run an **A/A test first** to catch tooling bugs (an A/A test still swings a
  meaningful amount by chance).
- **Pre-commit the sample size; never call it early on a peek.** Testing after every
  observation at a nominal 5% gives a false winner 26% of the time. Sequential
  statistics (GrowthBook, for one, offers them) are the exception: they are built
  for looking early, at the price of a larger sample.
- **Most tests do not win.** Published success rates: 8% (Airbnb search), 10%
  (Booking.com, Google Ads, Netflix), 15% (Bing), 33% (Microsoft); definitions
  differ. At a 10% success rate, 22% of "significant" wins are false, so repeat a
  surprising one.

## A/B vs bandit

- **A/B (fixed split)** for permanent structural decisions (pricing, core UX)
  where you need clean causal certainty and long-term learning.
- **Multi-armed bandit (Thompson Sampling is the production default)** for
  many-variant (5+), short-lived, high-traffic optimization (Black Friday, paid
  campaigns) to minimize regret. Bandits trade clean data for short-term revenue,
  and need a conversion floor before routing meaningfully (below it they behave
  like round-robin).

## Bot filtering

Filter at the edge/server before trusting any delta: exclude known crawler UAs;
watch for 0-second-session / ~100%-bounce spikes and metronome hit patterns.
Unfiltered, a bandit can "declare a winner" optimized for scraper behavior.

## Instrumentation

- Instrument **real events**: GA4 recommended events (`generate_lead`, `purchase`,
  `add_to_cart`) plus custom scroll-depth at 25/50/75/90 (GA4's default scroll
  event fires only at 90%). GA4 calls the ones you mark **key events**;
  "conversions" now means key events shared with Google Ads.
- GA4 **bounce rate is now the inverse of engagement rate** (<10s, no key event,
  <2 pageviews = not engaged) — a different definition than Universal Analytics.
- Heatmaps/session recordings **generate hypotheses**; A/B **validates** them.
  Prioritize with RICE/ICE. Clean up feature-flag/experiment branches within 1-2
  sprints to avoid flag rot.

## Tooling (version-gate)

Names, tiers, and pricing drift — verify before recommending:

- **Edge/framework:** the Flags SDK (`flags` on npm, Next.js and SvelteKit, any
  provider) with Vercel Flags or another provider behind it; Cloudflare Workers for
  platform-agnostic edge assignment. One test needs no SDK: the two files above are
  enough.
- **Experiment/flag platforms:** GrowthBook (warehouse-native, keeps data in your
  infra), Statsig (warehouse + bandits), PostHog (analytics + flags + replay +
  experiments). Flags and A/B tests have converged into one primitive.
- **Cookieless analytics:** Plausible, Umami, Fathom (no consent banner; you lose
  returning-user recognition).
- **Qualitative:** Microsoft Clarity (free) — since October 31, 2025 it enforces a
  consent signal for visits from the EEA, the UK and Switzerland, and works only in
  part without one. Session recording without consent has also drawn US wiretapping
  claims (CIPA); have it checked.

## Fact ledger

- **STABLE (method):** server/edge assignment + server-rendered HTML kills flicker
  and protects CWV; server-side exposure logging; the sample-size formula; ≥2-week
  multi-cycle; A/A first; bandit-vs-A/B decision + bandit conversion floor; bots
  contaminate data; ad-blockers eat client events; real-event instrumentation.
- **DRIFT-PRONE (version-gate):** tool names/pricing; `proxy.ts` naming; Clarity
  consent rules; GA4 default scroll threshold and bounce definition.
- **Do not quote** lifts from case studies, "AI CRO tool" uplift, or an average
  conversion rate without its sample. One that names it: median 6.6% across 41,000+
  pages built on Unbounce (2024 report).

## Sources

- Aurora Scharff — the precompute pattern (edge A/B in Next.js): https://aurorascharff.no/posts/the-precompute-pattern-encoding-dynamic-data-into-urls-in-nextjs/
- Philip Walton — performant A/B testing at the edge: https://philipwalton.com/articles/performant-a-b-testing-with-cloudflare-workers/
- Next.js — the `proxy` file: https://nextjs.org/docs/app/api-reference/file-conventions/proxy
- Vercel — feature flags: https://vercel.com/docs/flags
- Google Search Central — A/B testing without search damage: https://developers.google.com/search/docs/crawling-indexing/website-testing
- Kohavi, Deng, Vermeer — A/B Testing Intuition Busters, KDD 2022 (success rates, false positives, formula): https://exp-platform.com/abtestingintuitionbusters/
- Evan Miller — How Not to Run an A/B Test (peeking, formula): https://www.evanmiller.org/how-not-to-run-an-ab-test.html
- GrowthBook — sequential testing: https://docs.growthbook.io/statistics/sequential · vs PostHog: https://posthog.com/compare/posthog-vs-growthbook
- Braze — multi-armed bandit method: https://www.braze.com/resources/articles/multi-armed-bandit
- GA4 — key events: https://support.google.com/analytics/answer/9267568 · Clarity — consent: https://learn.microsoft.com/en-us/clarity/setup-and-installation/consent-management
- Unbounce — Conversion Benchmark Report: https://unbounce.com/conversion-benchmark-report/
- web.dev — Core Web Vitals (guardrails for tests): https://web.dev/articles/vitals
