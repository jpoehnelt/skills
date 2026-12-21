---
name: comms-unslop
description: Cut machine-written patterns from prose and UI chrome while keeping meaning and voice, or flag them without rewriting. Use when planning, building, or reviewing web pages or UI chrome, or when drafting or editing prose, docs, PR descriptions, commit messages, replies, or UI copy.
---

# Unslop

Edit text to remove AI patterns. Scan for the patterns below, then rewrite. Preserve meaning and match the intended tone. Keep the author's vocabulary, cadence, and uncertainty. Do not add claims or certainty the draft lacks.

Repo facts (from AGENTS.md): automated prose, brand-term, and SEO or frontmatter lint commands, banned legacy brand terms, and single-source constant files for pricing, limits, and contact details.

For detection-only requests, quote each pattern and suggest a fix. Do not rewrite the whole draft, and do not claim to know whether AI wrote it.

## Run automated checks first

Run the repo's automated prose, brand-term, and frontmatter checks first so mechanical defects (em dashes, curly quotes, banned legacy product names, frontmatter length caps, bare URLs, unlabeled code fences) are caught deterministically. Spend manual editing on judgment calls: cutting filler sections, flattening aphorisms, and checking factual grounding.

## Content

- **Superficial -ing phrases.** "highlighting...", "ensuring...", "showcasing...". Delete or give a real source.
- **Vague attributions.** "Experts believe", "Studies suggest". Name the source or delete.
- **Factual grounding.** Verify dates, metrics, handles, emails, and capability or pricing claims against code or primary sources before keeping them. Derive repeated prices, limits, and contact emails from typed constants rather than hand-copied prose.

## Language

- **AI vocabulary.** Additionally, crucial, delve, enduring, enhance, fostering, garner, interplay, intricate, landscape (abstract), pivotal, showcase, tapestry (abstract), testament, underscore, vibrant. Use plain words.
- **Fancy ways to say "is".** "serves as", "stands as", "boasts", "features". Say "is" or "has".
- **"Not just X, but Y."** State the point directly.
- **Dramatic contrasts.** "X, not Y" disclaimers that deny what no reader assumed. Cut the denial.
- **Rule of three.** Use the natural number of items.
- **Synonym cycling.** Pick one name for a thing and repeat it.
- **False ranges.** "from X to Y" where X and Y are not on a scale. List the topics.

## Style

- **Em dashes.** Avoid them entirely. Use periods or commas. No en dashes or hyphen substitutes.
- **Colon overuse.** Colons are fine before a list or example, not as mid-sentence connectors.
- **Boldface overuse.** Do not bold every proper noun or acronym.
- **Inline-header lists.** A bold label that restates the line ("**Performance:** Performance improved") becomes prose. A bold lead-in that names the item and is followed by new detail is fine.
- **Title case headings.** Use sentence case.
- **Decorative emojis and curly quotes.** Remove them.

## Communication artifacts

- **Chatbot phrases.** "I hope this helps!", "Let me know if...", "Certainly!". Remove.
- **Sycophancy.** "Great question! You're absolutely right!" Answer directly.

## Filler

- "In order to" becomes "To". "Due to the fact that" becomes "Because". Delete "It is important to note that".
- **Hedging.** "could potentially possibly be argued" becomes "may".
- **Generic conclusions.** "The future looks bright." State specific plans or facts. Cut closing recaps that only repeat the point.

## Jargon and plain speech

- **Abstract metaphor nouns.** Substrate, wedge, vector, locus, vantage, nexus, bedrock, scaffolding, modality, paradigm, gold-plating, ratchet, endgame, north star, flywheel, "API surface". Use the concrete word.
- **Say what it does, not how it feels.** "SQL you can read" names a feeling. "`.toSQL()` returns the exact string sent to the database" names a mechanism. If a sentence could appear unchanged in another project's docs, cut it.
- **Dense sentences.** If the reader must backtrack, split it. One idea per sentence.
- **Active voice.** Name the actor: "queries are validated" becomes "the compiler validates queries". Passive is fine when the actor is unknown or irrelevant.
- **Adverbs.** "runs quickly" becomes "is fast" or the number. An adverb propping up a verb means the verb is wrong.
- **Plain words.** utilize and leverage become use, facilitate becomes help, numerous becomes many.
- **Mannered prose.** Aphorisms, rhetorical fragments, personified code, figurative verbs. Say the literal thing.
- **Over-compression.** Dropped articles, verbless fragments, arrows, and abbreviations make the reader decode. Write whole sentences.

## Structure and AI detectors

- **Unslop is not an AI-detector bypass.** Word and punctuation cleanup improves readability, yet neural detectors such as Pangram still classify editorial LLM-written prose near 100% AI because they read token-distribution smoothness and discourse cadence, not banned words.
- **Skip humanizer tricks.** Staccato fragments, self-answered rhetorical questions, forced casualness, and synthetic bulleting hurt clarity and raise detector humanizer scores without lowering AI classification.
- **Replace editorial glue with primary artifacts.** When drafting empirical or research notes, let literal URLs, exact paths, real domain examples, verbatim quotes, compact tables, and plain literal captions carry the piece; avoid date-first sentence openers (`"On <date>, I..."`), gerund subjects (`"Checking X found..."`), synonym cycling across examples, and advisory wrap-ups, and use plain repeated `"I checked..."` / `"X had..."` sentences.
- **Start from a human draft when voice matters.** For narrative essays or opinion pieces, start from the author's own draft, outline, or dictated notes and edit lightly instead of regenerating whole paragraphs.
- **Use detectors as diagnostics, not proof.** When a detector MCP such as Pangram is connected with segment output enabled, inspect flagged passages to locate templated framing and commentary; never present a detector score as proof of authorship. See [AI detectors guide](./references/ai-detectors.md).

## UI chrome

Apply these rules to every web surface (landing pages, app screens, docs, dialogs, and cards) before choosing a layout and again when reviewing the rendered page. Ground layouts in the repo's own tokens so avoiding Wave 1 SaaS defaults (dark slate, purple glows, `Inter`) does not collapse into Wave 2 defaults (warm parchment, single italicized serif accent words, ghost step numerals). See [UI slop patterns](./references/ui-slop-patterns.md).

- **Eyebrows, kickers, and overlines.** Ban small uppercase or wide-tracked labels (eyebrows, kickers, overlines, pretitles), category pills, and badges above any heading (`h1` to `h6`, page header, section, card, or modal) unless the user explicitly asks for one. Open directly with the heading. Remove `eyebrow`, `kicker`, `overline`, and `pretitle` props and template defaults from shared components. Put context in supporting copy, and keep only real navigation breadcrumbs (`<nav aria-label="Breadcrumb">`) or live entity state.
- **Decorative tags, badges, and icons.** Remove non-interactive category chips, decorative tags, `Sparkles` icons on routine controls, pastel `PRO`/`AI`/`NEW` pills, fake `Cmd+K` search boxes, and version or status badges with no live state. Use numbered labels only for real sequences, never ghost `01`/`02`/`03` numerals on peer items. Keep badges that communicate live state and chips that serve a user action.
- **Repeated feature cards and dashboard KPI strips.** Use a list or table for peer features that need only a short explanation instead of 3-card icon-in-a-tinted-box grids, forced Bento mosaics, canned dark rounded bottom CTA slabs, or uniform 4-card KPI strips with mandatory percentage pills and unscaled sparklines. Give the main claim room for a concrete example or real product screenshot.
- **Unsourced proof.** Verify metrics, customer logos, testimonials, and status claims against their sources. Omit unsupported claims, placeholder `"Alex M."` quotes, 5-star pills, and any proof block that would be empty.
- **Decorative motion and fake interactivity.** Remove pulsing dots on static labels, blinking cursors on static text, repeated scroll reveals, bouncy or elastic easing, and hover-lift, glow, or pointer cursors on non-interactive cards. Use crisp deceleration motion only to show a meaningful change.
- **Ornamental backgrounds, borders, and chrome.** Ban radial hero glows, decorative grid or dot-matrix backgrounds, glassmorphism over blobs, fake macOS traffic-light window dots, thick side-stripe borders (`border-l-4`) on routine cards, gradient-clipped text, and single italicized accent words in headlines. Use a flat surface and one text color.
- **Card-in-card wrappers and modal reflex.** Avoid multi-band cards (header bar, body, muted footer bar) around content that already sits in a section, a card per paragraph, or modal dialogs for simple inline edits. Use whitespace, hairlines, and inline editing instead.
- **Unrequested chrome.** Filter bars, search boxes, sort toggles, count badges, and decorative icons on every alert or heading that the task did not ask for. Cut them.

## Verify

- Automated prose, brand-term, and frontmatter checks pass with zero banned legacy terms.
- Dates, metrics, emails, and pricing claims match code or typed constants.
- No em dashes, emojis, curly quotes, title case headings, or words from the AI vocabulary or metaphor noun lists remain.
- Paragraphs have no stacked participial tails, repeated scope openers, humanizer gimmicks, or prose repeating table values.
- Every sentence states a fact, instruction, or number. UI surfaces have no eyebrows, kickers, overlines, decorative pills, side-stripe card borders, icon-box grids, fake window chrome, glows, grids, non-interactive hover lifts, or unrequested filter bars.
- On rendered pages, check the first viewport and every section at phone and desktop widths: zero unrequested eyebrows, kickers, overlines, or badges above headings, and every proof claim has a source.
- Meaning, technical accuracy, and the author's stated uncertainty are unchanged.
