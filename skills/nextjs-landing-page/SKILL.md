---
name: nextjs-landing-page
description: Implements a landing page in Next.js App Router with React + shadcn/ui + Tailwind - RSC/client-component boundaries, shadcn setup, next/image & next/font, and the streaming-metadata gotcha. Use when asked to build, scaffold, or fix a Next.js landing page, resolve 'use client' errors, set up shadcn, or fix a blank-head/unindexed page. Not for copy, visual design, animation, or SEO strategy.
---

# nextjs-landing-page

Build the page in Next.js App Router with client boundaries at the leaves, so the
bundle stays small and the copy stays server-rendered.

## The failure this fixes

The single most-documented Next.js failure: putting `"use client"` too high — at
a `layout.tsx` or page shell. Because the directive is a *module boundary*,
everything imported below it (and everything those imports pull in) gets bundled
for the browser. Worse for a landing page: a file marked `"use client"` cannot
export `metadata`/`generateMetadata` (the build fails), so title and description
get dropped or set from an effect, and copy that waits for an effect or a client
fetch is missing from the initial HTML — the whole SEO point of Next.js, gone.

## When to use / when NOT to use

Use to implement/scaffold/fix a Next.js App Router landing page: RSC boundaries,
shadcn/Tailwind setup, `next/image`/`next/font`, rendering strategy, and the
framework gotchas.

Not for: copy (`landing-page-copywriting`), section order
(`landing-page-structure`), palette/type (`visual-design-system`), animation
design (`scroll-motion` — this skill only wires the `"use client"` boundary it
needs), Core Web Vitals / SEO strategy (`web-vitals-and-seo`), or WCAG
(`landing-page-accessibility`).

## Workflow

1. **Default to Server Components; push `"use client"` to leaves.** Every `app/`
   file is a Server Component (0 KB JS) unless marked. Keep hero copy, proof,
   pricing, and FAQ server-rendered; mark only the interactive leaf (a button, a
   form, the animated element). Auditing boundary placement is the highest-leverage
   bundle fix.
2. **Keep server subtrees server-rendered inside client parents.** Pass Server
   Components as `children` to a Client Component and they stay on the server — the
   escape hatch for heavy/server-only logic. Use `next/dynamic` for heavy
   client-only libs (charts, the `motion` API).
3. **Choose rendering: prerendered by default** for marketing; request-time only
   for genuinely personalized content. **Read `next.config` first**: with
   `cacheComponents: true` (what `create-next-app` 16 writes) refresh data with
   `'use cache'` + `cacheLife('hours')`, and `export const revalidate` or
   `dynamic` fails the build; without it, `revalidate` is still the ISR switch.
   **Never stream metadata**: prefer a static `metadata` export; if
   `generateMetadata` must fetch, cache it, or the tags land in `<body>` after
   the first HTML.
4. **Set up shadcn/Tailwind correctly.** shadcn is *open code* (`npx shadcn@latest add`
   vendors source into your repo — you own it, upstream sync is manual). The July
   2026 Base UI default, Tailwind v4 `@theme inline`, and the layering model are
   version-dependent — see `references/nextjs-implementation.md` and verify against
   the changelog.
5. **Wire images and fonts for zero CLS.** `next/image` with `preload` and
   `fetchPriority="high"` on the LCP hero (`priority` is deprecated since Next 16;
   use it only on 15 and older) and `sizes` set; `next/font` self-hosts and
   generates fallback metrics. Details in the reference.
6. **Patch before you ship.** React2Shell (CVE-2025-55182) was the first of several
   critical RCEs; the releases that fixed it are themselves vulnerable now. Do not
   pin a version from memory or from an old advisory: run `npm view next dist-tags`,
   move to the newest release of a supported major, rebuild and redeploy. A clean
   `npm audit` is not proof, it can lag the vendor's advisories by a week or more.
   Floor and history: the reference.

## The rules

- **`"use client"` is contagious down the import tree** — every module the file
  imports ships to the browser too.
- **`"use client"` and `metadata`/`generateMetadata` cannot coexist** in one file.
- **Children-as-props keeps subtrees server-rendered** even inside a client parent.
- **Prerendering is the marketing default;** server-only libs (markdown, formatting)
  ship zero bytes when kept in Server Components.
- **Stream content, not metadata.**
- **shadcn output needs de-defaulting** — v0/Cursor emit stock "grayscale PDF"
  shadcn; theme the tokens (the aesthetic choices are `visual-design-system`).
- **Self-hosting works, CDN speed is extra** — one `next start` process runs every
  feature, but serving the static shell from a CDN edge needs platform support.
  For a page with no interactivity, Astro ships no framework JS by default — point
  there when the page won't grow into an app.

## Output

A Next.js App Router landing page with client boundaries at the leaves, metadata in
the prerendered `<head>`, `next/image`/`next/font` wired for zero CLS,
shadcn/Tailwind set up with themed tokens, a passing `next build` that lists the
page as static (`○`), and `next` on the newest release of a supported major.

## References

- `references/nextjs-implementation.md` - RSC boundary patterns, shadcn open-code
  + Base UI switch + Tailwind v4 gotchas, image/font specifics, rendering with and
  without Cache Components, the security floor, and the fact ledger.
