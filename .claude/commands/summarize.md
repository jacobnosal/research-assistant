Summarize this source: $ARGUMENTS

The argument is a file path, URL, or arXiv ID. Optional size flags: `--tier1 <chars>` (default 8000), `--tier2 <chars>` (default 60000).

Derive a slug. Do not ask for confirmation — begin immediately.

## Tiered Summarization (RLM Pattern)

Determine source length before deciding how to process it.

### Tier 1 — Small source (< 8,000 chars)
Read the source directly into context. Summarize in one pass.

### Tier 2 — Medium source (8,000–60,000 chars)
Use Bash to extract the source in windows. Process progressively:
1. Read first window, write notes to `notes/<slug>-chunk-1.md`
2. Continue until full document processed
3. Synthesize notes into final summary

### Tier 3 — Large source (> 60,000 chars)
Use file-based RLM pattern:
1. Split source into chunks using Bash
2. Spawn parallel researcher subagents (one per chunk)
3. Each researcher writes chunk notes to disk
4. Lead agent synthesizes all chunk notes

## Output Structure

```
## Key Claims
[Bulleted list of main assertions]

## Field Context
[Where this fits in the broader landscape]

## Technical Details
[Method, approach, or mechanism — with specifics]

## Limitations
[What the source acknowledges it doesn't cover or gets wrong]

## Follow-up Questions
[What this raises that isn't answered here]

## Verdict
[One sentence: is this worth reading in full, and why]

## Sources
[Any sources cited by the original, with URLs]
```

For Tier 3: append a **Coverage gaps** section noting chunks that were unclear or conflicting.

## Output
`outputs/<slug>-summary.md`
