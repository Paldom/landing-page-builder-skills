# Next.js Landing Page Implementation

Reference for `nextjs-landing-page`. Version-gate every framework-version claim
against the linked official docs — App Router, shadcn, and Tailwind move fast.
Checked in December 2026 with Next.js 16.5.3, React 19.3.1, Tailwind CSS 4.3 and
the shadcn CLI 4.24.

**Contents:** [RSC boundaries](#rsc-boundaries) · [shadcn & Tailwind v4](#shadcn--tailwind-v4) ·
[Images & fonts](#images--fonts) · [Rendering strategy](#rendering-strategy) ·
[Security floor](#security-floor) · [Fact ledger](#fact-ledger) · [Sources](#sources)

## RSC boundaries

- **Server-first default.** Every file under `app/` is a Server Component shipping
  0 KB JS unless it has `"use client"`. Keep hero copy, proof, pricing, FAQ server.
- **Client components at leaf nodes** — buttons, toggles, the animated CTA, a
  chat widget — never shared layouts or page shells.
- **`"use client"` is contagious.** The directive bundles the whole imported
  subtree; auditing its placement is the top bundle fix.
- **Children-as-props escape hatch.** Pass Server Components as `children` to a
  Client Component and they stay server-rendered.
- **`next/dynamic`** for heavy client-only libs (charts, rich text, the `motion`
  API). `{ ssr: false }` is for libraries that read `window` on import, and it is
  allowed only inside a Client Component: in a Server Component the build fails.
- **`experimental.optimizePackageImports`** in `next.config` for large icon/util
  packages. `lucide-react`, `date-fns` and other common ones are already on the
  built-in list, so check it before adding anything.
- **`"use client"` ≠ metadata:** a file with the directive cannot export
  `metadata`/`generateMetadata`; keep metadata in server files.

## shadcn & Tailwind v4

- **Open code, not a dependency.** `npx shadcn@latest add button` vendors `button.tsx`
  into `components/ui/` — you own and edit it; there is no version bump. The
  tradeoff is a real maintenance tax: upstream fixes need a manual merge. Preview
  with `add button --dry-run` and `--diff`; never `--overwrite` edited files.
- **[VERSION-GATE] Base UI default (July 2026).** New `shadcn init` scaffolds Base
  UI; Radix stays supported via `npx shadcn@latest init -b radix`. Check `style`
  in `components.json` (`base-*` or `radix-*`) before writing component code. Key
  API changes: Radix's `asChild` → Base UI's `render` prop
  (`<Menu.Trigger render={<MyButton />}>`), and `data-state="open"` selectors →
  separate attributes such as `data-open` and `data-checked`. Existing apps need
  no migration; shadcn publishes an agent skill for doing it component by
  component.
- **[VERSION-GATE] Tailwind v4.** Config lives in CSS (`@import "tailwindcss"`,
  no `tailwind.config.js`). Use **`@theme inline`** when tokens reference other CSS
  vars (the standard shadcn pattern): the utility then reads `var(--background)`
  where it is used. With plain `@theme` it reads `var(--color-background)`, which
  is resolved once on `:root`, so a `.dark` class on any element below `<html>`
  *silently has no effect*. v4 tokens hold complete colors, so a leftover bare
  HSL triplet (`222 47% 11%`) does nothing until wrapped in `hsl()`. Monorepos need a
  `@source` directive pointing at shared UI packages (the JIT scanner skips
  `node_modules`).
- **Production layering:** `components/ui/` (raw) → `components/primitives/`
  (product-aware wrappers) → `components/blocks/` (page sections). Import through
  the wrapper layer so re-syncs have a small blast radius.
- **Escape the default look** with a theme generator (tweakcn) or CLI preset — the
  actual aesthetic decisions belong to `visual-design-system`. The stock neutral
  theme fails WCAG AA in one pair: `--muted-foreground` `oklch(0.556 0 0)` on
  `--muted` is 4.34:1. `oklch(0.54 0 0)` gives 4.64:1.

## Images & fonts

- **`next/image`:** `preload` + `fetchPriority="high"` on the LCP hero (else it
  lazy-loads and delays LCP); `loading="eager"` for other above-the-fold images;
  `sizes` so mobile doesn't fetch desktop images; explicit dimensions or a sized
  parent for `fill` to avoid CLS. `preload` replaced `priority` in Next 16.
- **Next 16 image defaults that surprise:** `images.qualities` is `[75]`, and any
  other `quality` is coerced to it until you list it; `images.domains` is
  deprecated in favour of `remotePatterns`. Keep `remotePatterns` narrow: the
  optimizer has had several critical bugs triggered by hostile images.
- **`next/font`:** self-hosts at build time and generates `size-adjust` /
  `ascent-override` metrics matching the fallback — this (not `display: swap`
  alone) drives font-swap CLS to near zero.

## Rendering strategy

- **Prerender by default** for marketing pages; request-time rendering only for
  genuinely personalized content; client-only rendering only for authenticated
  tools with no SEO value.
- **Two caching models — look at `next.config` first.** `create-next-app` 16 turns
  on `cacheComponents`; older apps usually do not have it.

  | | `cacheComponents: true` | not set |
  |---|---|---|
  | Refresh hourly | `'use cache'` + `cacheLife('hours')` in the function or page | `export const revalidate = 3600` |
  | `revalidate`, `dynamic`, `fetchCache` exports | build error | supported |
  | Static page with one live part | wrap the part in `<Suspense>`; the rest is prerendered | whole route turns dynamic when it reads `cookies()` or `headers()` |

  ```tsx
  import { cacheLife } from "next/cache";

  async function getStars() {
    "use cache";
    cacheLife("hours");
    const res = await fetch("https://api.github.com/repos/vercel/next.js");
    return (await res.json()).stargazers_count as number;
  }
  ```

- **Never stream metadata.** When `generateMetadata` waits for data at request
  time, Next.js sends the UI first and appends the tags to `<body>`. It waits
  only for crawlers on its `htmlLimitedBots` list (Bing, Facebook, LinkedIn,
  Slack and others); GPTBot, ClaudeBot and PerplexityBot are not on it. Use a
  static `metadata` export, or cache the fetch as above: then the tags are in the
  prerendered `<head>`. With `cacheComponents` an uncached fetch there stops the
  build.
- **`middleware.ts` is now `proxy.ts`** (Next 16, function `proxy`). The old name
  still works with a warning. It is a routing hook, not an authorization boundary.
- **Hosting:** `next start` runs every feature on one Node server. Serving the
  static shell from a CDN edge needs platform support; check the platform guide.

## Security floor

React2Shell (**CVE-2025-55182**, CVSS 10.0, disclosed Dec 3 2025, exploited in the
wild) is an unauthenticated RCE in the React Server Components protocol; apps were
exposed even without defining a Server Function. **Its "fixed in" releases are no
longer safe.** More unauthenticated RCEs were fixed through 2026, two of them in
the image optimizer and reaching back to Next 10.

| Line | Lowest release with no known critical or high advisory (Dec 23 2026) | Status |
|---|---|---|
| Next 16 | **16.5.2** | active |
| Next 15 | **15.5.31** | security fixes until Jan 31 2027 |
| Next 14 and older | none: the last release, 14.2.35, is open to the image-optimizer RCEs | unsupported, upgrade |

This table ages. Before you rely on it:

1. `npm view next dist-tags` for the newest release per line (`latest` for 16,
   `backport` for 15 when checked).
2. Read the [Next.js advisories](https://github.com/vercel/next.js/security/advisories)
   and the [support policy](https://nextjs.org/support-policy). Do not stop at
   `npm audit`: on Dec 23 2026 it still called 16.5.1 clean, eight days after the
   vendor published several high-severity advisories against it.
3. Apps on another RSC framework: React's own floor is 19.0.9, 19.1.10, 19.2.9 or
   19.3.1 (CVE-2026-126187, Oct 2026).

Rebuild and redeploy after the upgrade; a WAF rule is a stopgap. If an app was
online and unpatched for React2Shell on Dec 4 2025, rotate its secrets (Vercel's
own advice).

## Fact ledger

- **STABLE:** RSC server-first default; `"use client"` contagion;
  children-as-props; prerendering as the marketing default; `next/font` behavior;
  shadcn open-code + manual sync; metadata belongs in the first HTML.
- **DRIFT-PRONE (version-gate):** the security table; Cache Components (Next.js
  says the next major turns it on for everyone and removes the option); image prop
  names; Base UI default + `asChild`→`render`; Tailwind v4 `@theme inline`.
- **Do not quote** bundle-size savings in percent or case-study figures for these
  techniques: none of them has a traceable source. Measure the page in hand.

## Sources

- Server & Client Components: https://nextjs.org/docs/app/getting-started/server-and-client-components
- Images: https://nextjs.org/docs/app/getting-started/images · Fonts: https://nextjs.org/docs/app/getting-started/fonts
- Image component (`preload`, `qualities`): https://nextjs.org/docs/app/api-reference/components/image
- Package bundling: https://nextjs.org/docs/app/guides/package-bundling · Lazy loading: https://nextjs.org/docs/app/guides/lazy-loading
- Caching with Cache Components: https://nextjs.org/docs/app/getting-started/caching · Upgrading to 16: https://nextjs.org/docs/app/guides/upgrading/version-16
- Streaming metadata: https://nextjs.org/docs/app/api-reference/functions/generate-metadata#streaming-metadata
- Hosting: https://nextjs.org/docs/app/guides/deploying-to-platforms
- shadcn Base UI default: https://ui.shadcn.com/docs/changelog/2026-07-base-ui-default · Tailwind v4: https://ui.shadcn.com/docs/tailwind-v4
- Tailwind theme variables: https://tailwindcss.com/docs/theme
- React2Shell: https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components · https://nextjs.org/blog/CVE-2025-66478
- December 2026 release: https://nextjs.org/blog/december-2026-security-release · React CVE-2026-126187: https://github.com/react/react/security/advisories/GHSA-xqc2-xf4c-x3h3
