# DESIGN.md & Deterministic Enforcement

Reference for `visual-design-system`. How to encode a design system so an agent
ingests it, and how to enforce it so the agent cannot route around it.

**Contents:** [DESIGN.md structure](#designmd-structure) · [Tokens as roles](#tokens-as-roles) ·
[Authoring methods](#authoring-methods) · [Figma MCP & Code Connect](#figma-mcp--code-connect) ·
[Enforcement stack](#enforcement-stack) · [Fact ledger](#fact-ledger) · [Sources](#sources)

## DESIGN.md structure

A single repo-root file pairing machine-readable tokens with human-readable
rationale — the design-context counterpart to AGENTS.md/CLAUDE.md.

1. **YAML tokens** — normative values: `colors`, `typography`, `spacing`, `rounded`,
   `components`, with `{path.to.token}` cross-references. In the front matter, or
   in fenced `yaml` blocks inside the matching section. Inspired by **W3C DTCG**
   and exportable to it.
2. **Markdown body** — `##` sections. Any may be missing, but those present must
   keep this order: Overview, Colors, Typography, Layout, Elevation & Depth,
   Shapes, Motion & Micro-interaction, Voice & Content Strategy, Components, Do's
   and Don'ts. Other headings, such as the `## Direction` block from
   `landing-page-art-direction`, are allowed: put it after Overview.

Google Labs publishes the spec (Apache-2.0) with a CLI:

- `npx @google/design.md lint DESIGN.md` reports broken token references, contrast
  below WCAG AA, orphaned tokens and wrong section order as JSON. It exits 1 on
  **errors only**: low contrast and wrong order are *warnings*, so read the output
  or fail your gate on `summary.warnings`.
- `diff` compares two versions; `export --format css-tailwind` writes a Tailwind v4
  `@theme` block, `--format dtcg` a `tokens.json`.
- On Windows call it as `npx -p @google/design.md designmd lint DESIGN.md`.

**The format is alpha and actively changing** (checked with CLI 0.5.0, December
2026). `npx @google/design.md spec` prints the version you have installed.

## Tokens as roles

- "primary" is "the main ink color of the page", not `#1c1917`. Every consumer
  (button, header, link) references the role; a rebrand propagates by editing one
  line.
- Tokens carry *what*; prose carries *when/why*. A pure token dump still produces
  off-brand output because the agent has values but no judgment.
- The **Do's and Don'ts** section is the highest-leverage part — one "don't" per
  real bad output (see `aesthetic-budgets.md` for the ban-list).

## Authoring methods

- **Manual** — hand-write for greenfield brands.
- **Extract** (preferred when tokens already exist) — read `tokens.json` /
  Tailwind config / CSS variables and emit the file; don't re-type values.
- **Generate** — from a Figma file or a live URL; good for bootstrapping,
  drift-prone as a source of truth.

Keep the visual spec in DESIGN.md, *separate* from behavioral rules in
AGENTS.md/CLAUDE.md, and reference it from AGENTS.md so it loads only when UI is
being generated (avoids paying the token cost on every turn). Root instruction
files degrade past ~150-200 discrete instructions — keep them lean.

## Figma MCP & Code Connect

The Figma MCP server + Code Connect feed the agent real component/prop/import
mappings, so it emits `<Button variant="primary">` instead of guessing a Tailwind
div. The server works on every plan with a listed client; Code Connect needs a paid
plan and a Full or Dev seat. It still collapses to generic output
without a project rules file instructing the agent to reuse existing components.
It complements DESIGN.md (tokens); it does not replace the enforcement layer.

## Enforcement stack

Enforcement beats prose because rules under deadline get dropped. The
`ux-guardrails` sibling skill ships the write-time layer (a zero-dep lint wired
as PostToolUse/Stop hooks); stack the CI gates an agent cannot argue with on
top:

- **Lint:** ESLint `no-restricted-imports` (block legacy components) + custom
  `no-arbitrary-colors` / `no-hardcoded-colors` (raw hex → error),
  `no-arbitrary-spacing`, `no-inline-styles`.
- **Style:** Stylelint with the `stylelint-declaration-strict-value` plugin — raw
  hex/px where a variable is required fails the lint.
- **Types:** TypeScript **discriminated unions** so an invalid variant/prop combo
  is a *type* error.
- **Visual:** screenshot diff — Chromatic, Percy, or Playwright
  `toHaveScreenshot()` (agents misreport pixels they reason over as code; force a
  real-browser "prove it").
- **Accessibility:** axe-core in CI (`@axe-core/playwright` or the Storybook a11y
  addon) — the shared floor with `landing-page-accessibility`.

Operational rules:

- Prefer **semantic tokens** (`bg-card`, `variant="primary"`) — models reason
  about meaning, not hex math.
- Surface violations via a `PostToolUse` hook that exits 2: the write has already
  landed, but stderr reaches the agent as a deterministic repair instruction. Only a
  `PreToolUse` hook can stop a write.
- **Cap the self-correction loop** (~7 iterations) to avoid whack-a-mole and cost
  blowup.
- **Meta-rules:** forbid the agent editing lint/CI config, adding
  `eslint-disable`, casting to `any`, deleting failing tests, or "solving" a
  violation by minting a new token instead of using an existing one. Two-tier
  lint (loose for humans, zero-tolerance on AI diffs) plus protected config paths.

## Fact ledger

- **STABLE:** tokens plus prose in one file; tokens-as-roles; the budgets in
  `aesthetic-budgets.md`; the named tooling; enforcement over prose; cap-the-loop;
  layered agent files.
- **DRIFT-PRONE (version-gate):** the DESIGN.md section list, field names and lint
  rules (alpha; two sections were added since the first draft); Figma plan limits.
- **Do not quote** "slop scores", token-savings or adoption percentages: no
  traceable source.

## Sources

- DESIGN.md spec & CLI: https://github.com/google-labs-code/design.md
- Vercel — design-systems-to-agent-skills (source-verified extraction): https://github.com/vercel-labs/design-systems-to-agent-skills
- Making AI agents follow your design system: https://www.builder.io/blog/how-to-make-ai-agents-follow-your-design-system
- Figma MCP server: https://help.figma.com/hc/en-us/articles/32132100833559 · Code Connect: https://help.figma.com/hc/en-us/articles/23920389749655-Code-Connect
- W3C Design Tokens (DTCG): https://www.w3.org/community/design-tokens/
