# Voice examples and archetypes

Use these structural patterns and before/after pairs when drafting or editing in Justin's voice. Keep all output free of emojis, em dashes, en dashes, and curly quotes.

## Post archetypes

### 1. Benchmark or experiment note

1. Direct question or observation opener (1-2 sentences).
2. Short setup paragraph plus the exact code snippet or measurement config.
3. Compact table or chart with the raw results.
4. 2 to 4 factual observations noting surprises, outliers, or caveats.
5. Optional short `Thoughts` bullets, or stop after the results.

### 2. Practical script or how-to

1. Immediate concrete problem and what the script fixes (no backstory essay).
2. Terse literal sections matching the actual setup steps (`Permissions`, `Code`, `Trigger`).
3. Short honest caveat on limitations or edge cases.
4. Stop cleanly after the last step or link.

### 3. Field report or research writeup

1. Immediate `tl;dr` or concrete chronological opener.
2. Short 1 to 3 word sentence-case headings (`Methods`, `Missing segment`, `Finish line`).
3. Evidence first: tables, screenshots, exact numbers, or short blockquotes from primary sources.
4. Plain 1 to 2 sentence stakes explaining what breaks or changes in practice.
5. Short `Thoughts` list with uneven, concrete takeaways.

## Before and after rewrites

### Opening paragraph

Before:
> Modern developer tooling spans dozens of cloud regions, and understanding network latency is essential for building responsive automations. In this post, we explore how Apps Script compares across regions and what that means for your workflow.

After:
> Ever wonder what the ping time is between Google Apps Script and different Google Cloud regions? I ran a quick test across 20 regions using `UrlFetchApp.fetch`. Below are the results.

### Headings

Before:
- `Understanding the Hidden Cost of Cold Starts`
- `Putting It All Together: A Better Approach`

After:
- `Cold starts`
- `Workaround`

### Adding why it matters

Before:
> Latency is not just a technical metric. It is the silent bottleneck between user intent and product trust. Choosing the right region matters more than ever.

After:
> Each sequential fetch adds another round trip to the script execution budget. If your automation makes 50 calls inside a 6-minute limit, cross-region latency decides whether the job finishes or times out.

### Closing section

Before:
> Ultimately, shipping reliable automations requires balancing performance, maintainability, and clarity. As runtimes evolve, thoughtful region selection will continue to set strong teams apart.

After:
> ## Thoughts
>
> - Picking a region next to Apps Script (`us-central1` in my runs) cuts per-request overhead without changing any code.
> - Batch endpoints still beat region tuning when you control the server.

## Pre-publish checklist

- Opens directly on the test, problem, question, or `tl;dr` with zero warm-up prose.
- Every heading is 1 to 3 plain words in sentence case.
- Evidence (tables, code, screenshots, measurements, primary links) carries the bulk of the post.
- Zero fabricated first-person claims, zero consultant aphorisms, and zero wrap-up essays.
- Zero emojis, zero em dashes, zero en dashes, and zero curly quotes.
- Third-party example links are limited to items illustrated on the page and carry `rel="nofollow noopener noreferrer"`.
