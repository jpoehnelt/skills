# Skills

My personal collection of Agent skills. Enjoy!

## Install

Install one skill by its folder name:

```bash
npx skills install jpoehnelt/skills/<skill-name>
```

For example, `npx skills install jpoehnelt/skills/eng-change-checklist`.

### Declarative sync with `skills-sync`

Repos using multiple skills can declare composable profiles from [profiles.json](./profiles.json) in `.agents/skills.json` and pin every file (`SKILL.md`, `scripts/*`, `references/*`) in `skills-lock.json` v2:

```bash
npx @jpoehnelt/skills-sync pull --update
npx @jpoehnelt/skills-sync check
```

Available profiles: `base`, `effect`, `svelte`, `cloudflare`, `drizzle`, `web-content`, `autonomous`, `sentry`, and `macos`.

## Naming

- A skill that depends on a framework or platform starts with its name: `effect-`, `svelte-`, `alchemy-`, `cloudflare-`, `drizzle-`, `sentry-`, `reg-`.
- A skill that drives the GitHub CLI starts with `gh-`.
- Other skills start with a topic: `eng-` (engineering), `comms-` (communication), `agents-` (working with agents), `seo-` (search and SEO), `ui-` (UI delivery and auditing).

## Repo facts

These skills hold no project-specific commands, paths, or names. Each one lists the repo facts it expects, such as check commands, environments, or a Sentry project, and reads them from the repo's `AGENTS.md` or `CLAUDE.md`. Add those facts to your repo when you install a skill.

## Skills

### Engineering

| Skill | Description |
| --- | --- |
| [eng-change-checklist](./eng-change-checklist/SKILL.md) | Principles, scope tripwires, and a review checklist for planning or reviewing a non-trivial change. |
| [eng-blast-radius](./eng-blast-radius/SKILL.md) | Find what a change could break beyond its diff and prove the one fact it is safe because of. |
| [eng-benchmark-checklist](./eng-benchmark-checklist/SKILL.md) | Vet a performance measurement and check for contamination before reporting a speedup or regression. |
| [eng-tdd](./eng-tdd/SKILL.md) | Fix a bug test-first when a cheap regression test exists. |
| [eng-testing](./eng-testing/SKILL.md) | Decide whether to test, where a test lives, what it asserts, and which check to run. |
| [eng-migration](./eng-migration/SKILL.md) | Run and finish codebase migrations with ast-grep rules, ignore lists, shortcut bans, and a throwaway skill. |
| [eng-cutover-verification](./eng-cutover-verification/SKILL.md) | Prove a migration, library swap, or removal is complete, with an audit script. |
| [eng-state-machine](./eng-state-machine/SKILL.md) | Model an entity lifecycle as a state machine with a pure decide, one guarded write, and outbox events. |
| [eng-data-backward-compat](./eng-data-backward-compat/SKILL.md) | Evolve schemas, persisted rows, idempotency receipts, and SQL migrations without breaking existing data. |
| [eng-agent-dx-cli-scale](./eng-agent-dx-cli-scale/SKILL.md) | Score how well a CLI is designed for AI agents. |
| [eng-monorepo](./eng-monorepo/SKILL.md) | Maintain pnpm workspaces, Turborepo task graphs, shared TypeScript configs, and Changesets wiring. |
| [eng-qa-cujs](./eng-qa-cujs/SKILL.md) | Exercise critical user journeys across app surfaces with exploratory variations and evidence reports. |
| [eng-ai-features](./eng-ai-features/SKILL.md) | Ship user-facing AI features under grounding, consent, fallback, cost, and admin-isolation guardrails. |

### Communication

| Skill | Description |
| --- | --- |
| [comms-how](./comms-how/SKILL.md) | Explain how a subsystem works and where new code belongs. |
| [comms-why](./comms-why/SKILL.md) | Explain why code is shaped as it is, from git history, PRs, and other evidence. |
| [comms-interrogate](./comms-interrogate/SKILL.md) | Critique a diff with parallel reviewers and synthesize one verdict. |
| [comms-technical-writing](./comms-technical-writing/SKILL.md) | Writing standard for docs, skills, PR descriptions, and commit messages. |
| [comms-unslop](./comms-unslop/SKILL.md) | Remove machine-written patterns from prose. |
| [comms-justin-voice](./comms-justin-voice/SKILL.md) | Write and edit blog posts, notes, and articles in Justin Poehnelt's direct, evidence-first personal voice without emojis. |
| [comms-impact](./comms-impact/SKILL.md) | State a change's effect on users and the business: when someone does X, now Y, before Z. |
| [comms-slides](./comms-slides/SKILL.md) | Replace one-liners in slides and notes with plain claims and keep slide order consistent. |
| [comms-promo-video](./comms-promo-video/SKILL.md) | Plan, storyboard, build, score, and visually verify product launch and promo videos. |

### Agents

| Skill | Description |
| --- | --- |
| [agents-swarm](./agents-swarm/SKILL.md) | Fan out parallel subagents and aggregate PASS, ISSUES, or BLOCKED. |
| [agents-reflect](./agents-reflect/SKILL.md) | Turn session lessons into edits to skills or AGENTS.md. |
| [agents-correct](./agents-correct/SKILL.md) | Make a repeated agent mistake impossible with architecture, types, lint, or tests. |
| [agents-create-verification-skill](./agents-create-verification-skill/SKILL.md) | Generate a project-local skill that drives the real app like a user. |
| [agents-autonomous-loops](./agents-autonomous-loops/SKILL.md) | Design or repair scheduled coding-agent loops with deduplication, open-PR caps, and out-of-band state. |

### SEO and UI

| Skill | Description |
| --- | --- |
| [seo-coach](./seo-coach/SKILL.md) | Guide SEO and AEO strategy, technical pre-ship checks, and tool selection in short, scannable replies. |
| [ui-delivery](./ui-delivery/SKILL.md) | Design, implement, and verify web UI changes with UX research, accessibility, Storybook, and rendered evidence. |
| [ui-audit-loop](./ui-audit-loop/SKILL.md) | Audit desktop and mobile pages with Playwright screenshots, axe contrast, overflow checks, and an anti-slop loop. |

### GitHub CLI

| Skill | Description |
| --- | --- |
| [gh-pr-feedback-loop](./gh-pr-feedback-loop/SKILL.md) | Open a PR and drive it through CI and review to a clean head. |
| [gh-pr-commit-review](./gh-pr-commit-review/SKILL.md) | Review new commits on open PRs against their actual base. |
| [gh-ci-triage](./gh-ci-triage/SKILL.md) | Classify a red, cancelled, or flaky GitHub Actions run from log evidence. |
| [gh-issue-burndown](./gh-issue-burndown/SKILL.md) | Partition open GitHub issues into non-overlapping worktrees and focused PRs. |

### Frameworks and platforms

| Skill | Description |
| --- | --- |
| [effect](./effect/SKILL.md) | Effect v4 conventions for services, errors, runners, resources, and tests. |
| [effect-boundary-validation](./effect-boundary-validation/SKILL.md) | Decode untrusted input once at ingress with Effect Schema. |
| [effect-seam-migration](./effect-seam-migration/SKILL.md) | Extract domain logic into Effect packages before moving it to another runtime. |
| [svelte-ui-delivery](./svelte-ui-delivery/SKILL.md) | Apply Svelte 5, SvelteKit, Superforms, and shadcn-svelte conventions on top of `ui-delivery`. |
| [svelte-shadcn](./svelte-shadcn/SKILL.md) | Write and customize shadcn-svelte components: Bits UI, tailwind-variants, and Tailwind v4 tokens. |
| [reg-suit](./reg-suit/SKILL.md) | Diagnose failing reg-suit visual regression checks, missing baselines, deleted-story alerts, and flaky captures. |
| [alchemy-infra](./alchemy-infra/SKILL.md) | Change, deploy, and debug Alchemy v2 stacks and Infisical secrets. |
| [cloudflare-gradual-release](./cloudflare-gradual-release/SKILL.md) | Run, observe, and recover gradual Cloudflare Workers rollouts with probes, Workers Logs, and Alchemy reconciliation. |
| [cloudflare-edge-hardening](./cloudflare-edge-hardening/SKILL.md) | Harden Cloudflare Workers, WAF/BIC rules, security headers, CSP, CSRF, capped bodies, SSRF egress, and telemetry scrubbing. |
| [drizzle-postgres](./drizzle-postgres/SKILL.md) | Change, generate, push, and verify PostgreSQL schemas managed with Drizzle ORM. |
| [jj](./jj/SKILL.md) | Work safely with Jujutsu (`jj`) in colocated Git repos, parallel workspaces, megamerges, and GitHub PRs. |
| [nix-darwin](./nix-darwin/SKILL.md) | Manage macOS defaults, Homebrew casks, Lix or Nix settings, and Home Manager with a nix-darwin flake. |
| [sentry-bugfix](./sentry-bugfix/SKILL.md) | Triage Sentry errors for an environment and deliver a fix PR. |
| [sentry-perf](./sentry-perf/SKILL.md) | Find and fix performance regressions from Sentry spans and web vitals. |
| [stately](./stately/SKILL.md) | Find, check, and visualize state machines with Stately and its bundled model checker. |

## License

[MIT](./LICENSE)
