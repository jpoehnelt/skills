# UI slop patterns and deterministic checks

LLM-generated web UIs converge on a narrow set of visual templates because models sample from the median of starter kits and SaaS landing pages. Banning one cliché without grounding the layout in real repo tokens pushes the model straight into the next gravity well.

## Two waves of template convergence

- **Wave 1 (Tailwind / SaaS default).** Dark slate canvases (`bg-slate-950`), indigo-to-violet or cyan gradients, `Inter` everywhere, centered hero with eyebrow pill and solid/ghost dual buttons, 3-card Lucide icon grids, glassmorphism (`backdrop-blur` with `border-white/10`), dot or grid backgrounds, and radial spotlight glows.
- **Wave 2 (editorial overcorrection).** When prompts ban Wave 1 without specifying the project's own tokens, models fall back to warm parchment (`#F4F1EA` / `#F5F4ED`), condensed display serifs (such as `Instrument Serif`) with one italicized colored accent word (often terracotta), uppercase eyebrows on every section, and `01` / `02` / `03` mono sequence markers.

Break both waves by starting from the repo's real design tokens, typography, and content structure rather than layering negative prompts on a blank canvas.

## Pattern catalog

### Headings, typography, and chrome

- **Eyebrows, kickers, and overlines.** Small uppercase or wide-tracked labels (`text-xs uppercase tracking-widest`), pretitles, or pills stacked above `h1` to `h6` headings, section headers, cards, or modals. Open directly with the heading; keep only real `<nav aria-label="Breadcrumb">` navigation or live entity state.
- **Gradient-clipped or gimmick accent headlines.** `background-clip: text` gradients or a single italicized accent-colored word inside an otherwise plain headline. Use one flat text color and readable contrast.
- **Ghost `01` / `02` / `03` numerals.** Oversized muted or monospace step numbers pasted over cards or paragraphs that are not a real ordered sequence.
- **Sparkles and decorative badge sprawl.** `Sparkles` or `Wand2` icons on routine controls, pastel `PRO` / `AI` / `NEW` / `Beta` pills on navigation or table rows, and fake `Cmd+K` search triggers when no command palette exists.

### Cards, grids, and dashboards

- **Thick colored side-stripe borders.** `border-l-4` (or `border-left` / `border-right` >= 3px) used as default styling on cards, list items, or callouts. Reserve accent borders for true semantic callouts or selected states when the design system defines them.
- **Icon-in-a-tinted-box grids.** Equal-height 3-card or 6-card grids where every card places a generic outline icon inside a small tinted square or circle above a bold title and two lines of muted gray text.
- **Uniform 4-card KPI strips.** Four equal-width metric cards pinned to the top of every dashboard with a giant number, a mandatory green or red percentage delta pill in the corner, a dim tracked micro-label, and an unscaled decorative sparkline. Show the data structure the task needs (tables, detail views, or asymmetric summaries) instead.
- **Forced Bento grids and canned bottom CTA slabs.** Packing unrelated two-sentence blocks into a multi-span card mosaic, or closing every page with a centered dark rounded `"Ready to get started?"` box and two generic buttons.
- **Fake macOS traffic-light window chrome.** Red, yellow, and green dots wrapped around static code snippets, mock terminals, or decorative preview frames.
- **Glassmorphism over blobs.** Translucent `backdrop-blur` cards floating over colorful gradient orbs where translucency hurts text contrast and serves no real layering need (unlike a sticky header or popover).
- **Default modal reflex.** Reaching for a modal dialog for simple inline edits or short forms instead of editing in place.

### Motion and fake interactivity

- **Hover states on non-interactive cards.** `hover:-translate-y-1`, glow borders, or `cursor-pointer` on static cards that do not navigate or trigger an action.
- **Bouncy or elastic easing.** Overshooting spring curves on routine transitions instead of crisp deceleration (`cubic-bezier(0.16, 1, 0.3, 1)` or the repo's motion tokens).
- **Decorative motion.** Pulsing dots on static status text, blinking cursors on static headings, and repeated scroll-reveal fade-ins on every block.

### Fake proof and sidebar boilerplate

- **Fabricated social proof.** Generic `"Alex M., VP of Growth"` quotes, 5-star pills, placeholder avatar stacks, logo strips, and clean placeholder metrics (`$48,250`, `99.9%`).
- **Cookie-cutter app sidebars.** Prefixing every navigation link with a generic outline icon plus a mandatory bottom-left profile card when text hierarchy fits the app better.

## Enforcement ladder

Prose rules alone are easy for agents to skip. Catch recurring slop patterns higher up the stack:

1. **Component APIs.** Remove `eyebrow`, `kicker`, `overline`, and `pretitle` props and default badges from shared `Hero`, `PageHeader`, `SectionHeader`, and `CardHeader` components.
2. **Static lint (`ast-grep` / ESLint / Stylelint).** Ban `eyebrow|kicker|overline|pretitle` identifiers in UI code; flag `background-clip: text`, `border-l-4` on non-alert components, and `uppercase` + `tracking-widest` / `tracking-wider` on `<p>`, `<span>`, and `<div>` elements unless suppressed with a reason.
3. **Rendered Playwright invariants (`ui-audit-loop`).** Inspect computed styles on every audited route for uppercase/wide-tracked siblings above `h1` to `h6` outside `<nav aria-label="Breadcrumb">`, `background-clip: text` headings, `border-left-width >= 3px` on routine cards, and `cursor: pointer` or hover-lift transitions on non-interactive elements.
