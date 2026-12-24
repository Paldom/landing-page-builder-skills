<p align="center">
  <img src="assets/icon.svg" alt="Landing Page Builder Skills icon" width="112"/>
</p>

# Landing Page Builder Skills

**Ten skills that take a coding agent from "make me a landing page" to one with its own look, copy from real customers, and code that is fast, accessible and safe to deploy.**

[Quick start](#quick-start) · [Skills](#skills) · [Why it helps](#why-not-just-ask-the-agent) · [The whole page in one go](#the-whole-page-in-one-go) · [Limits](#limits)

[![CI](https://github.com/Paldom/landing-page-builder-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/Paldom/landing-page-builder-skills/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![skills.sh](https://skills.sh/b/Paldom/landing-page-builder-skills)](https://skills.sh/Paldom/landing-page-builder-skills)

🎨 **pick a look** → ✍️ **structure and copy** → 🧱 **build in Next.js** → 🎞️ **add motion** → ♿ **speed, SEO, accessibility** → 🧪 **test it**

[Agent Skills](https://agentskills.io) for developers and founders who build marketing pages with Claude Code, Codex, Cursor or another coding agent, and are tired of the same centered hero with a purple gradient. Use one skill for one job, or all ten for a whole page. Copy, structure, design and testing work with any stack; the build skill is for Next.js, React, Tailwind CSS and shadcn/ui.

## What you get

- 🎨 **A page that does not look generated.** The agent commits to a named direction before it writes code, and says which default look it rejected.
- ✍️ **Copy in your customers' words.** Headlines come from reviews and support tickets. No invented numbers, quotes or countdowns.
- 🧱 **Code for the current Next.js.** Checked by building against Next.js 16.5, React 19.3 and Tailwind CSS 4.3 in December 2026.
- 🚦 **A check on every edit.** A lint with no dependencies runs as a Claude Code hook and stops on failed contrast, a missing `alt` or a lost focus style.
- ♿ **Speed and accessibility with sources.** Core Web Vitals, WCAG 2.2 AA and the EU and US dates, each with a link to check.
- 🧪 **A/B tests you can believe.** No flicker, a sample size worked out first, and an honest "do not test this" for small traffic.

## Quick start

You need Node.js 22.20 or newer for the installer, and an agent that reads Agent Skills.

```bash
npx skills add Paldom/landing-page-builder-skills
```

Then ask in plain words, or call a skill by name:

```text
/landing-page-art-direction a booking tool for small marinas
write the hero from the reviews in reviews.txt
make the feature cards fade in as you scroll
/ux-guardrails install it here and clear what it finds
```

The last one is quick to try. On a brand-new Next.js project with stock shadcn/ui, it found this (paths shortened):

```text
app/globals.css:63 [CRITICAL] [color.contrast-pair] --muted-foreground on --muted is 4.34:1 — below 4.5:1 (WCAG AA)
components/ui/button.tsx:6 [advisory] [motion.transition-all] transition: all animates everything incl. layout — list transform/opacity/color explicitly
```

| Other ways to install | Command |
| --- | --- |
| Specific agents | `npx skills add Paldom/landing-page-builder-skills -a claude-code -a codex` |
| GitHub CLI 2.90 or newer | `gh skill install Paldom/landing-page-builder-skills` |
| Claude Code plugin | `/plugin marketplace add Paldom/landing-page-builder-skills`, then `/plugin install landing-page-builder-skills@landing-page-builder-skills` |

## Skills

| Skill | Use it when | What you get | Try |
| --- | --- | --- | --- |
| [`landing-page-art-direction`](skills/landing-page-art-direction/) | You start a page, or yours looks like every other one | A named direction: page shape, type, palette, motion, and the default it rejects | `/landing-page-art-direction a coffee roaster` |
| [`landing-page-structure`](skills/landing-page-structure/) | You do not know which sections you need, or in what order | A section plan that reads as one argument, with places for buttons and proof, and a short form | `plan the sections for our launch page` |
| [`landing-page-copywriting`](skills/landing-page-copywriting/) | The words are vague, or there are none yet | Headline, subhead, bullets, proof and button text built from real customer language | `rewrite our hero, it says nothing` |
| [`visual-design-system`](skills/visual-design-system/) | Colors, fonts and spacing drift from screen to screen | A palette, type and spacing budget in a `DESIGN.md` your agent can follow | `/visual-design-system from brand.md` |
| [`ux-guardrails`](skills/ux-guardrails/) | You want design rules enforced, not suggested | A lint with 20 rules, wired as Claude Code hooks and usable in CI | `/ux-guardrails install it here` |
| [`nextjs-landing-page`](skills/nextjs-landing-page/) | You build the page, or a `use client` or metadata error blocks you | A prerendered App Router page with small bundles, early hero image and a patched Next.js | `build this page in Next.js with shadcn` |
| [`scroll-motion`](skills/scroll-motion/) | You want scroll effects without a slow page | The lightest tool that does it: CSS first, then GSAP or Motion, with reduced motion respected | `add a progress bar tied to scroll` |
| [`web-vitals-and-seo`](skills/web-vitals-and-seo/) | The page is slow, or search and AI crawlers do not see it | Content in the first HTML, a plan for LCP, INP and CLS, safe structured data | `why is our hero image so late?` |
| [`landing-page-accessibility`](skills/landing-page-accessibility/) | Keyboard and screen-reader users must be able to buy too | WCAG 2.2 AA fixes in the code, and a short manual test to run | `/landing-page-accessibility check this page` |
| [`landing-page-experimentation`](skills/landing-page-experimentation/) | You want to know which version works | A test without flicker, the visitors it needs, bot filtering, and GA4 events | `can we A/B test this with 2,000 visits a week?` |

## Why not just ask the agent?

A good model builds a landing page from one sentence. These are places where a remembered fact or a default goes wrong, and what the skills do instead:

| Common default | With the skills |
| --- | --- |
| The hero image uses `priority`, and hourly data uses `export const revalidate` | Next.js 16 deprecated the first, and its default setup refuses to build with the second. The skill reads your config and uses the current form |
| "Update to the version that fixed React2Shell" | Those releases have known critical holes now. The skill sends the agent to the newest supported release |
| A scroll library for a simple fade | A few lines of CSS that all browser engines support since October 2026, with a fallback |
| "57% of visitors never scroll", so everything goes on top | That figure is viewing time, not people. Popular numbers without a source are named and left out |
| Design rules in a prompt, which fade as the session grows | A hook that checks each edit |

## The whole page in one go

Paste [docs/setup-prompt.md](docs/setup-prompt.md) into a fresh session and fill in one line about your product. It runs the skills in this order, with a check after every step, and never commits:

1. **[Required]** Direction: the look, written down before any code.
2. **[Required]** Strategy: sections, copy and design tokens.
3. **[Required]** Build: the page in Next.js, then motion where it earns its place.
4. **[Required]** Harden: speed, search and accessibility.
5. **[Optional]** Measure: an A/B test, or a user review if traffic is too low for one.

## Limits

- **No promised conversion lift.** Good structure and copy help; nobody can tell you by how many percent. The skills say so too.
- **It does not replace customer research.** Without reviews, tickets or interviews, the agent says so and collects a small sample first. It does not make quotes up.
- **Accessibility needs a person.** Automated checks find a minority of problems. The skill gives you a keyboard and screen-reader pass to do. The legal dates are not legal advice.
- **The build skill is Next.js only,** and the lint reads `.tsx`, `.jsx`, `.css` and `.html`. The automatic hook is for Claude Code; other agents can run the same check in CI.
- **Versions move.** Facts were checked in December 2026. The skills tell the agent what to look up again before it relies on them.

Need a design system for a whole product, or an audit of an existing one? See [design-system-skills](https://github.com/Paldom/design-system-skills). Only want prose that sounds human? See [noslop](https://github.com/Paldom/noslop).

## Contributing and support

Contributions are welcome: [CONTRIBUTING.md](CONTRIBUTING.md) has the process and the checklist, and the [Code of Conduct](CODE_OF_CONDUCT.md) applies. Questions go to [SUPPORT.md](SUPPORT.md), bugs and ideas to the [issue templates](../../issues/new/choose), security problems privately as [SECURITY.md](SECURITY.md) describes.

Skills live in `skills/`, one folder each, with their test cases beside them. `make check` runs every check that CI runs. Agent instructions are in [AGENTS.md](AGENTS.md), and what changed is in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE) © 2026 Paldom

<!-- attribution:start -->
---

[![Built with skillskit](https://img.shields.io/badge/built%20with-skillskit-F5A623)](https://github.com/Paldom/skillskit)

Scaffolded with [skillskit](https://github.com/Paldom/skillskit) — eval-first Agent
Skills tooling. This line is yours to delete; nothing checks for it.
<!-- attribution:end -->
