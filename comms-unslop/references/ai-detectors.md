# Structural cadence and AI detectors

Cleaning up banned words, em dashes, and boilerplate headings makes copy easier to read, but it does not turn LLM-authored prose into human writing for neural detectors such as Pangram. Use this reference to separate readability fixes from voice and detection limits.

## Why word cleanup leaves detector scores near 100% AI

Lexical checks catch surface tells (stock AI words, em dashes, bold lead-in lists, textbook transitions). Modern neural detectors evaluate token probabilities across multi-sentence windows: phrasing habits, sentence transitions, how evidence is introduced, and how sections close.

Across clean, technical prose rewrites tested against Pangram 4.1:

- Long analytical paragraphs that were stripped of all lexical tells still scored 93% to 100% AI with High confidence.
- Short, bare-fact captions and compact markdown tables were the main passages classified as Human Written.
- Rewriting a full 1,000-word draft from scratch with an LLM keeps the underlying probability curve intact even after vocabulary, contractions, and punctuation are fixed.

## Structural templates that survive lexical checks

When reviewing model-drafted prose, look beyond word choice for these recurring sentence and paragraph shapes:

- **Stacked participial tails.** Sentences that bolt extra clauses onto the end with `", finding..."`, `", leaving..."`, or `", bringing the total to..."`. Split them into separate statements or cut the trailing clause.
- **Repeated scope openers.** Starting consecutive sections with `"On <date>, I <verb>..."`, `"Out of <N> <items>..."`, or `"Across all <N> <items>..."`. Vary what opens each section (the finding, the outlier, or the table).
- **Symmetrical example parades.** Four consecutive one-sentence summaries in identical `"Name verbs X"` form. Group only what shares a point, or let a table carry the comparison.
- **Prose that narrates tables.** Paragraphs that spell out every number already shown in a table or chart caption right below them. Let the table hold the matrix and use prose only for the takeaway or anomaly.
- **Advisory wrap-ups.** Ending a technical note with a general takeaway paragraph aimed at `"whoever manages your site"` or `"anyone building X"`. End on the data or a narrow scope boundary unless the document is a how-to guide.

## Anti-patterns that backfire

Do not rewrite drafts to chase a lower detector score using superficial style tricks:

- **Humanizer prompts.** Running LLM-on-LLM paraphrase passes raises Pangram's humanizer score without flipping the document away from AI Generated.
- **Staccato fragments and self-answered Q&A.** Inserting one-word lines (`"Barely."`, `"Two obvious caveats."`) or rhetorical questions breaks the prose rhythm, reads as performative, and can double the humanizer signal inside list and summary blocks.
- **Forced casualness.** Overusing slang, fake humility, or fabricated first-person anecdotes violates `comms-technical-writing` without changing token-level predictability.

## Getting an authentic voice when it matters

When the target score is genuinely human voice (essays, opinion posts, personal notes):

1. Start from the author's own rough draft, transcript, or raw field notes.
2. Edit lightly for accuracy, links, clarity, and factual consistency rather than rewriting entire paragraphs.
3. Strip filler, leave real idiosyncrasies alone, and keep numbers in compact tables or figure captions rather than reworded prose blocks.

## Using Pangram MCP as a diagnostic

Pangram is a metered API (`check_for_ai` and `check_for_similarity` charge separate credits). Follow these rules when a Pangram MCP server is configured:

1. Extract only the article body text from rendered output or source markdown, excluding site chrome, navigation links, code blocks, and JSON-LD snippets.
2. Call `check_for_ai` with `include_segments: true` once to get passage-level windows and confidence levels before editing, rather than running blind iterations.
3. Inspect the highest-confidence AI windows for the structural templates listed above, plus any remaining summary wrap-ups.
4. Report detector output honestly as statistical evidence, never as proof of authorship or as an automated pass/fail claim without running the check.
