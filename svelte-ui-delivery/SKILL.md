---
name: svelte-ui-delivery
description: Apply Svelte 5, SvelteKit, Superforms, and shadcn-svelte conventions on top of ui-delivery. Use when building or modifying Svelte 5 pages, forms, components, or shadcn-svelte and Bits UI primitives.
---

# Svelte UI delivery

Follow `ui-delivery` for discovery, UX research, experience design, layout, accessibility, Storybook, tests, and rendered evidence. This skill adds Svelte 5, SvelteKit, Superforms, and shadcn-svelte specifics.

Repo facts (from AGENTS.md or the app's AGENTS.md): where shared primitives and feature components live, the token file and Tailwind v4 wiring, theme-color and token lint commands, Storybook commands, and check, test, and build commands.

## Primitives and imports

- Place feature components in `components/<feature>/` as PascalCase `.svelte` files.
- Add shadcn-svelte primitives with its CLI (`pnpm dlx shadcn-svelte@latest add <name>`) rather than hand-writing them. `svelte-shadcn` covers writing, customizing, and re-syncing them.
- Import single icon files (for example `@lucide/svelte/icons/<name>`), not the whole icon package.

## Svelte 5 and SvelteKit

- **Svelte 5 runes only:** `$state`, `$derived`, `$effect`, `$props`, snippets, and `{@render}`. No `export let`, `$:`, `on:` directives, or `<slot>`.
- **Data loading:** load data in `+page.server.ts` or `+layout.server.ts`, remote functions, or the API; components do not `fetch`. Run Effect programs only through the repo's boundary runners (`effect`). Keep statically adapted server code prerenderable.
- **Tokens and Tailwind v4:** read semantic token utilities (`bg-background`, `text-muted-foreground`, `var(--...)`). Never pair a light-mode ink token on a dark subtle surface (such as `bg-destructive-subtle`), and never rely on `dark:` utilities with raw colors.
- **Container queries:** use `@container` with `@sm:` and `@lg:` variants inside sidebars and split panes.
- **Bits UI bindings:** forward `$bindable` values and keep controlled state behind a thunk in Bits UI wrappers (`svelte-shadcn`).
- **Derived state over sync effects:** clamp indices and compute dependent view state with `$derived`, not `$effect` plus `untrack`, which leaves the first render inconsistent.
- **Keyboard shortcuts and Bits UI:** exclude ARIA `combobox`, `listbox`, and `menu` roles from global keydown handlers (Bits UI triggers render `<button>`, not `<select>`).
- **HTML escaping:** never pass untrusted data to `{@html}`.

## Forms with Superforms

- With Superforms and Effect Schema, validate on the server with `superValidate(effect(schema))` (adapter from `sveltekit-superforms/adapters`) and return `fail(400, { form })` on errors.
- Validate on the client with `superForm(data.form, { validators: effectClient(schema) })`.
- Preserve progressive enhancement: keep form controls usable and render server `form.error` on initial load before hydration or without JavaScript.

## Verify

- Every check in `ui-delivery` passes.
- Svelte 5 runes only (no legacy syntax), no component-level `fetch`, no untrusted `{@html}`, Bits UI controlled state stays behind a thunk, global shortcuts exclude ARIA menu/listbox/combobox roles, and forms remain usable with `form.error` rendered before hydration.
