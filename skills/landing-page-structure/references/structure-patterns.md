# Landing Page Structure Patterns

Reference for `landing-page-structure`. The spines and counts are working defaults
from practice, not measurements — **never promise a lift from them.**

**Contents:** [Section-order spines](#section-order-spines) ·
[Hero patterns by funnel temperature](#hero-patterns-by-funnel-temperature) ·
[Form: single vs multi-step](#form-single-vs-multi-step) ·
[Proof placement](#proof-placement) · [Fact ledger](#fact-ledger) · [Sources](#sources)

## Section-order spines

Adapt, don't ship verbatim. The order must express the page's argument.

**B2B SaaS conversion spine (single dominant offer):**
1. Hero — outcome + audience + why-trust + primary CTA
2. Proof strip — logo bar or one specific stat
3. Problem / stakes — the cost of inaction
4. Solution / mechanism — how it works
5. Product tour or bento feature grid
6. Role / use-case section — high-ticket only
7. Pricing — 3 tiers, "Most Popular" middle anchor
8. FAQ — objection handling
9. Final CTA — repeat the primary action + reassurance microcopy

**Narrative CRO arc (proof adjacent to claims):**
Hook (name their exact pain) → Stakes → Mechanism → Proof-for-mechanism →
Objection handling → CTA.

**9-block B2B variant (credibility-first):** Hook → **Proof** → Problem →
Solution → Mechanism → Results → Objection → CTA → FAQ. Moving proof *before* the
problem to establish credibility is a valid, deliberate reordering — still an
argument, not a default stack.

The diagnostic across all spines: **the reorder test.** If sections can be
shuffled without hurting comprehension, the page has no story.

## Hero patterns by funnel temperature

Match hero *style* to how warm the traffic is:

- **Product-shot hero** — real screenshot/UI; solution- and product-aware traffic.
- **Split-screen** — copy left, product right; general SaaS default.
- **Interactive demo / "try it" hero** — product-aware, high-intent.
- **Big-typographic hero** — brand/positioning play; needs strong copy to carry it.
- **Brutalist-minimal** — distinctive brand statement; weaker at explaining.

All heroes still answer *what / who / why-trust / what-next* in the first screen.
Video heroes are a legitimate *style* only if they don't blow the load-time
budget (they can underperform static/single-stat heroes, largely via LCP
penalties — see `web-vitals-and-seo`).

## Form: single vs multi-step

- **Field count first.** Default ~3 fields B2C, ~4-5 B2B. For each field ask "what
  happens in the next step without this?" and cut it if the answer is "nothing".
  The best-documented counts come from checkouts: 11.3 fields on average where 7-8
  would do (Baymard, 2024).
- **Single-step under ~5 fields** — step-transition overhead exceeds the benefit.
- **Multi-step at ~5+ fields or genuine conditional/sequential logic.** Order:
  low-effort fields first (email, single choice), sensitive fields (phone,
  budget) last; always a labeled step indicator ("Step 2 of 3"); capture email
  on step one so abandonment still yields a lead.
- **Match to intent.** Cold traffic tolerates one field; warm/high-intent traffic
  tolerates progressive profiling. (Form *accessibility* — labels, error
  linking — is `landing-page-accessibility`; testing variants is
  `landing-page-experimentation`.)

## Proof placement

- Put at least one proof element in the first screen.
- Place each proof *adjacent to the specific claim or objection it answers* (ROI
  proof near pricing, security near the form).
- Proof placed too early reads generic; placed only at the bottom it arrives too
  late. Footer-only proof ≈ no proof.
- Cap distinct proof *types* at 3-5; a wall of badges reads as a used-car lot. Copy for proof is `landing-page-copywriting`.

## Fact ledger

**Measured, with a named source:**
- Attention: 57% of page-viewing time is above the fold, 74% in the first two
  screens (NN/g eye-tracking, 2018, 1920×1080). This is time, not people.
- Checkout forms: 11.3 fields on average, 7-8 needed (Baymard, 2024).

**Working rules (experience, no reliable numbers):** one dominant CTA; proof beside
its claim; message match between ad and hero first; specific named proof over
"trusted by thousands"; about 3 pricing tiers; the 3-5 proof-type cap.

**Popular statistics to leave out**, because no source for them can be found: that
more than half of visitors never scroll, conversion rates by number of form fields,
the percent gained by moving a CTA or adding a "Most Popular" badge. An average
conversion rate means nothing without its sample either. If the user brings one, ask
where it is from.

## Sources

- NN/g — scrolling and attention: https://www.nngroup.com/articles/scrolling-and-attention/
- Baymard — form fields in checkout: https://baymard.com/research-articles/checkout-flow-average-form-fields · the 7-8 field target: https://baymard.com/blog/cart-abandonment-rate
- Landing page statistics traced to their sources, with the untraceable ones named: https://www.digitalapplied.com/blog/landing-page-statistics-2026-conversion-data-points
- Reorder test / 5-part arc: https://roast.page/blog/landing-page-story-structure
- 9-block B2B sequence, and why order matters: https://witscode.com/blogs/high-converting-landing-page
- NN/g — scrolljacking: https://www.nngroup.com/articles/scrolljacking-101/
- Section sequencing as continuous argument: https://vantage-design.com/resources/landing-page-content-flow/
- Multi-step form thresholds: https://blog.hubspot.com/marketing/multi-step-forms
