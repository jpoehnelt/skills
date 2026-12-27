---
name: ui-delivery
description: Design, implement, and verify web UI changes with UX research, accessibility, Storybook, and rendered evidence. Use when creating or modifying components, pages, forms, or layouts; fixing responsive, dark-mode, or accessibility issues; writing Storybook stories; or collecting screenshots for a visible change.
---

# UI delivery

Framework-agnostic rules for designing, building, and verifying web UI changes. Pair with framework skills such as `svelte-ui-delivery` or `svelte-shadcn` when present, `comms-unslop` for copy and UI chrome, `ui-audit-loop` for multi-route visual audits, and `reg-suit` for CI visual baselines.

Repo facts (from AGENTS.md or the app's AGENTS.md): where shared primitives and feature components live, the token file and fonts, layout primitives, theme-color and token lint commands, Storybook port and commands, visual-regression setup, the local dev command (with dynamic port and health URL) and seeded sign-in, and check, test, and build commands.

## Discover and research before designing

- Run [`scripts/ui-surface-snapshot.mjs`](scripts/ui-surface-snapshot.mjs) `[--root DIR]... KEYWORD...` to list matching components, shared primitive folders, routes, consumers, stories and tests, and global CSS tokens.
- Reuse before creating. Put generic primitives in the repo's shared UI package or `components/ui/`, and feature components in `components/<feature>/`. Avoid loose top-level components and new barrel files.
- Before creating or significantly modifying a component, do UX research to understand best practices and alternatives. Review established design systems and WAI-ARIA Authoring Practices, then weigh viable alternatives against the user's task before choosing a design.
- Import single icons rather than whole icon libraries.

## Decide the experience

- Inspect the existing surface: a supplied screenshot, a focused story, or the running app. State the user's task, how often they do it, and the friction the change removes.
- Choose the smallest presentation that serves the task. Prefer contextual help over persistent copy in navigation, inline edits over default modals, and keep instructions needed to complete an action visible. Ban eyebrows, kickers, and overlines (small uppercase or wide-tracked labels above headings, cards, or section headers), decorative badges, status pills, `Sparkles` icons on routine controls, icon-in-a-tinted-box grids, uniform 4-card KPI strips with unscaled sparklines, thick side-stripe card borders (`border-l-4`), fake macOS traffic-light chrome, glassmorphism over blobs, hero glows, background grids, card-in-card wrappers, and unrequested filter bars. Never add `eyebrow`, `kicker`, `overline`, or `pretitle` props to shared hero, page-header, section, or card components.
- On documentation and guide pages, bound visual density: show one worked example at a time (or collapsible disclosures) with distinct tab labels, collapse code snippets past ~25 lines while keeping full-file copy, switch tab bars with more than 5 items to a native `<select>`, and avoid repeating the same catalog multiple times on one index page.
- Read the UI chrome rules and UI slop catalog in `comms-unslop` before choosing page, hero, or section layouts. Ground palette and typography in the repo's design tokens so avoiding dark-slate/purple defaults does not collapse into parchment-and-italic-serif templates. Use project content to decide which sections the page needs. Inspect shared hero, page-header, and section components for default eyebrows, badges, or copy before reusing them.
- Preserve hierarchy, density, and scan order at phone and laptop widths with realistic content. Size inline micro-visualizations (sparklines, mini-grids, status glyphs) to match their adjacent text line height, and omit empty caption or legend spacers when unused. Contextual help must work by pointer, keyboard, and touch without triggering adjacent actions or moving focus.
- A persistent notice or banner needs a defined audience, observable rendering condition, supported user action, and either a permanent invariant or a named owner and removal condition.

## Build

- **Tokens and dark-mode contrast:** read colors, radius, and type from global CSS tokens rather than raw palette classes or hex, `rgb()`, or `hsl()` literals. Define every new token in both light and dark themes and verify every foreground and background semantic pairing in both modes.
- **Layout and overflow:** components inside sidebars or split panes adapt with container queries (`@container`), not viewport breakpoints. Give side rails fixed pixel widths. Design at phone width first and ban unguarded `100vw` or `calc(50% - 50vw)` full-bleed rules that overflow when scrollbars appear.
- **Focus return and draft reset:** when a panel, modal, shortcut, or action (save, ratify, restore, dismiss) closes or hides a surface, return keyboard focus to the invoking control. Clear or refresh component drafts and footer state on route or entity-ID navigation.
- **Disabled controls and pointer safety:** on disabled link-buttons (`<a>`), suppress click and keyboard activation handlers and hover styles. Cancel active touch or pointer gestures when a component becomes disabled or enters multi-touch pinch.
- **Motion and accessibility:** animate only `transform` and `opacity` with crisp deceleration easing (repo motion tokens or `cubic-bezier(0.16, 1, 0.3, 1)`, never bouncy or elastic curves), honor `prefers-reduced-motion`, never transition focus rings, and never add hover lift, glow, or `cursor-pointer` to non-interactive cards. Use real elements (`button`, `a`, `nav`), semantic landmarks, one `h1` per page, valid heading outlines, labels on every control, visible focus, meaningful `alt`, and at least 4.5:1 text contrast.
- **Forms and settings:** identify what a settings change commits before choosing how to save it. Prefer an explicit save for changes to access or groups of settings that users should review together. For contextual actions, compare editable values to saved values, and keep a way to close a separate editor when there are no changes. Validate with a colocated schema, trim before length or email checks, return generic client messages on service failure, and log detail server-side.
- **Safety:** escape at render and never inject untrusted raw HTML. Show a failure state on failed reads, never an editable empty state. Never change pricing, limit, permission, or data-handling claims as a copy edit.

## Storybook and tests

- Keep stories few: one comprehensive gallery or matrix story per component or page, plus at most one interactive `play` story for keyboard, focus, or state. Fix accessibility-addon violations rather than silencing them.
- If a Storybook MCP server is connected, read its story instructions first and use its test tool. Otherwise verify props from source and existing stories.
- Ground story fixtures in real domain values rather than invented hierarchy tiers or retired UI categories. Wrap container-query (`@container`) stories in a fixed pixel-width outer wrapper so `fitToContent` captures do not collapse.
- Register new visual stories in the visual catalog in the same change when auto-discovery is off. Approving screenshot baselines is a human decision; route failing visual statuses to `reg-suit`.
- Component tests assert behavior, contracts, and ARIA semantics, never CSS classes, styling, or raw tags. Exercise the production composition and each affected entry point. When an editor owns a draft, verify cancel, reopen, route navigation, and that a pristine draft triggers no work.

## Rendered evidence

- For an isolated component change, a focused Storybook story is enough. Run the app when routing, loaders, persistence, or cross-component interaction need verification.
- Start the dev server with a dynamic port (`--port 0` when supported) and poll its health endpoint until HTTP 200 before navigating in a browser.
- Verify `scrollWidth <= clientWidth` at **360px** and **1280px** with long realistic data (64-character identifiers, wide tables, editor toolbars), in both light and dark modes, by keyboard only, and with reduced motion on. When a page uses scroll-spy navigation, verify the active highlight resets at `y=0` after scrolling down and returning to the top.
- When form actions appear after an edit, verify that the focused field stays in place and that related buttons wrap together in narrow containers.
- Review the first viewport and full page at both widths against the UI chrome rules in `comms-unslop`. Check the rendered output of shared components for unrequested eyebrows, kickers, overlines, or badges above any heading.
- Capture and embed screenshots for the PR (never ask the user to open `localhost`). Use `ui-audit-loop` for full multi-route visual audits. After a cross-cutting CSS or layout pass, re-capture every referenced screenshot target so no stale images remain.
- Mask volatile values (generated prices, counts, timestamps, live metrics) in visual-proof captures instead of disabling proofs: add `data-screenshot-mask` on container-fixed elements (block, grid/flex cell, `<tbody>`, `<input>`, or fixed `min-width` span, never `display: inline` where width shifts reflow neighboring text), or use per-route or per-story mask selectors (`parameters.screenshots.mask` in Storybook) with a neutral mask color.

## Verify

- UX research was done before creating or significantly modifying a component.
- Check, lint (including token and theme-color rules), test, build, and Storybook build (when stories changed) pass.
- `scrollWidth <= clientWidth` verified at 360px and 1280px with zero unguarded `100vw` or `50vw` rules.
- Light and dark semantic contrast, keyboard focus return, draft reset on navigation, disabled link suppression, and reduced motion verified in the rendered UI.
- No hard-coded colors, no unrequested eyebrows, kickers, or overlines above headings, valid heading outline, and failed reads not shown as empty editable state.
