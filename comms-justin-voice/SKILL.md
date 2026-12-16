---
name: comms-justin-voice
description: Write and edit blog posts, notes, essays, and long-form articles in Justin Poehnelt's direct, evidence-first personal voice without emojis. Use when drafting, rewriting, or reviewing personal technical posts, research writeups, field reports, or editorial articles in Justin's style.
---

# Justin's voice

Write blog posts, notes, and articles in Justin Poehnelt's personal voice: direct, plain-spoken, evidence-first, and free of emojis or editorial fluff.

Repo facts (from AGENTS.md): author notes, datasets, scripts, links, or prior drafts supplied for the piece, plus any target site link-attribute rules.

## Voice baseline

- **First person when earned.** Use plain conversational first person (`I ran`, `I checked`, `Below are the results`) when reporting work the author actually did or observed.
- **Evidence carries the page.** Put working code snippets, compact tables, screenshots, quotes, and primary links up front so prose only needs to connect and explain them.
- **Honest uncertainty and dry asides.** Admit limits casually (`I am far from an expert in X, but...`, `Timezone is set to ..., though I do not think that matters`) instead of fake humility or consultant hedging.
- **No emojis.** Never put emojis in headings, prose, callouts, charts, or lists.

## Structure and rhythm

- **Open straight into the work or question.** Start with what you tested, noticed, or built (`Ever wonder what the ping time is...`, `tl;dr ...`, `I checked...`). Cut abstract scene-setting and warm-up paragraphs.
- **Short paragraphs.** Keep most paragraphs to 1 to 3 sentences with concrete subject-verb openers. Mix short blunt statements with occasional longer conversational sentences when recounting a real sequence of steps or events.
- **Drop smooth essay glue.** Cut transition crutches like `To be fair`, `In other words`, `What this means is`, and `It is worth noting`.
- **Terse literal headings.** Use 1 to 3 words in sentence case (`Strategy`, `Permissions`, `Trigger`, `Runtime workarounds`, `Missing segment`, `Methods`, `Thoughts`). Avoid clever gerund headlines or magazine subheads.
- **Plain stakes.** State why a finding matters in 1 or 2 concrete, mechanical sentences showing what breaks or what changes for the reader. Never use aphorisms, manifesto lines, or `Here is why that matters`.
- **Clean endings.** End with a short `Thoughts` section of uneven, concrete bullets, or stop cleanly right after the final table, screenshot, or link. Skip generic summary paragraphs.

## Examples, links, and punctuation

- **Show only examples on the page.** Name or link third-party sites only when directly illustrating a point (for instance, paired with a screenshot or specific comparison). Never pad articles with raw domain lists or gratuitously call out slow third-party sites.
- **External link attributes.** On published web articles, add `rel="nofollow noopener noreferrer"` to external third-party example and reference links unless the target repo specifies stricter attributes.
- **Plain ASCII punctuation.** Use periods, commas, colons (only before lists or examples), and parentheses. Never use em dashes, en dashes, or curly quotes.

## Boundaries and workflow

1. Read the author's notes, data, scripts, and drafts first. Preserve real wording, numbers, and caveats instead of smoothing them into generic prose.
2. Never invent first-person anecdotes, fake test runs, fake mistakes, or unverified metrics to make prose feel human. If lived context is missing, ask the author or write strictly from observed facts.
3. Draft or revise using the structures in [references/voice-examples.md](./references/voice-examples.md).
4. Pair with `comms-unslop` for mechanical cleanup and `comms-technical-writing` for claim precision.

## Verification and voice-dump workflow

- **Voice-dump first, minimal copyedit second.** When drafting new prose from spoken notes or a rough first pass, preserve the author's exact sentence order, lexical choices, and uneven cadence. Remove transcription fillers, fix spelling and typos, and repair capitalization or punctuation without paraphrasing sentences into generic assistant prose.
- **Check voice before finishing.** If `voice-mcp` is available in the environment, score drafts via `voice-mcp score --sort-lowest <path>` (or MCP tools `voice_score` and `voice_verify`) to catch AI-drifted chunks (`< 0.70`) before committing. Flag low-scoring chunks to the author or restore original phrasing rather than padding punctuation counts.
