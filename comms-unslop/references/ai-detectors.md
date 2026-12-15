# Structural cadence and AI detectors

Cleaning up banned words, em dashes, and boilerplate headings makes copy easier to read, but it does not turn LLM-authored prose into human writing for neural detectors such as Pangram. Use this reference to separate readability fixes from voice and detection limits.

## Why word cleanup leaves detector scores near 100% AI

Lexical checks catch surface tells (stock AI words, em dashes, bold lead-in lists, textbook transitions). Modern neural detectors evaluate token probabilities across multi-sentence windows: phrasing habits, sentence transitions, how evidence is introduced, and how sections close.

Across empirical rewrites tested against Pangram 4.1:

- Long analytical paragraphs stripped of lexical tells still scored 93% to 100% AI with High confidence.
- Prompted style imitations (casual notes, short-paragraph blog imitations, unpolished run-ons, staccato fragments) still scored 100% AI, while casual or staccato passes raised `humanizer_score` up to 0.247.
- Replacing editorial prose with primary artifacts (exact URLs as link text, complete named domain lists, verbatim quotes, plain tables, literal screenshot captions, and repeated simple declarative sentences) dropped scores to 0% AI (100% Human Written, 0.0 `humanizer_score`) on technical research notes and significantly shifted multi-section notes toward Human Written segments.

## Structural templates that survive lexical checks

When reviewing model-drafted prose, look beyond word choice for these recurring sentence and paragraph shapes:

- **Stacked participial tails.** Sentences that bolt extra clauses onto the end with `", finding..."`, `", leaving..."`, or `", bringing the total to..."`. Split them into separate statements or cut the trailing clause.
- **Date-first openers and gerund subjects.** Sentences starting with `"In <month year>, I checked..."` or `"Checking those pages found..."` frequently trigger AI windows even in factual copy. Move the time phrase to the end (`"I checked ... in <month year>."`) and use plain concrete subjects (`"Those pages had..."`).
- **Symmetrical example parades and synonym cycling.** Repeating `"Author verbs X"` with a different synonym verb on every item reads templated. State plain repeated frames, or put parallel attributes in a list or table.
- **Editorial commentary and UX gloss.** Interpreting obvious facts (`"so readers know..."`, `"separates X from Y in the same world"`, `"even one honest line beats..."`) triggers AI windows faster than bare observation. State what is literally on the page and stop.
- **Prose that narrates tables.** Paragraphs that spell out every number already shown in a table or chart caption right below them. Let the table hold the matrix and use prose only for the takeaway or anomaly.
- **Advisory wrap-ups.** Ending a technical note with a general takeaway paragraph aimed at `"whoever manages your site"` or `"anyone building X"`. End on the data or a narrow scope boundary unless the document is a how-to guide.

## Anti-patterns that backfire

Do not rewrite drafts to chase a lower detector score using superficial style tricks:

- **Humanizer prompts.** Running LLM-on-LLM paraphrase passes raises Pangram's humanizer score without flipping the document away from AI Generated.
- **Staccato fragments and self-answered Q&A.** Inserting one-word lines (`"Barely."`, `"Two obvious caveats."`) or rhetorical questions breaks the prose rhythm, reads as performative, and can double the humanizer signal inside list and summary blocks.
- **Forced casualness.** Overusing slang, fake humility, or fabricated first-person anecdotes violates `comms-technical-writing` without changing token-level predictability.

## Keeping scores low without faking voice

Depending on the document type, pick one of two honest approaches:

1. **For narrative essays and personal voice:** start from the author's own rough draft, transcript, or dictated notes, and edit lightly for accuracy, links, and typos rather than regenerating sentences.
2. **For empirical research and field notes:** strip editorial framing and turn the page into primary artifacts: exact URLs/paths, named domain lists from source data, verbatim quotes, literal screenshot captions (`Screenshot of example.com.`), compact tables, and plain repeated declarative sentences.

## Using Pangram MCP as a diagnostic

Pangram is a metered API (`check_for_ai` and `check_for_similarity` charge separate credits). Follow these rules when a Pangram MCP server is configured:

1. Extract only the article body text from rendered output or source markdown, excluding site chrome, navigation links, code blocks, and JSON-LD snippets.
2. Call `check_for_ai` with `include_segments: true` once to get passage-level windows and confidence levels before editing, rather than running blind iterations.
3. Inspect the highest-confidence AI windows for the structural templates listed above, plus any remaining summary wrap-ups.
4. Report detector output honestly as statistical evidence, never as proof of authorship or as an automated pass/fail claim without running the check.
