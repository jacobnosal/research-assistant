Research this topic thoroughly: $ARGUMENTS

## Workflow

This is a multi-step research workflow. Do not skip steps.

### Step 1 — Plan

Derive a slug: lowercase, hyphens, ≤5 words (e.g., `quantum-error-correction`).

Write a research plan to `outputs/.plans/<slug>.md`:
- Research objective (one sentence)
- 5–8 key questions to answer
- Evidence needed (papers, web sources, data, primary docs)
- Scale decision: direct search (narrow topic, 1–2 questions) vs. researcher subagents (broad survey, multiple domains)
- Task ledger (checklist of steps)
- Decision log (record all significant choices made during research)

Then STOP and present the plan to the user. Ask: "Proceed with this research plan? Reply 'yes' or tell me what to change." Do NOT continue until the user confirms.

### Step 2 — Gather Evidence

**For direct search (narrow topics):** Use `perplexity_research` for comprehensive coverage, supplement with `perplexity_ask` for specific sub-questions, use WebFetch against arXiv API and Semantic Scholar for academic papers.

**For broad topics (subagent runs):** Spawn researcher subagents (2–4 parallel researchers maximum). Each researcher gets:
- A specific sub-question focus
- An output file path (`outputs/.drafts/<slug>-research-<N>.md`)
- The full arXiv and Semantic Scholar API URLs to use

Use file-based handoffs: researchers write to disk, you read their outputs before synthesizing.

### Step 3 — Synthesize Draft

You (the lead agent) write the synthesis. Do not delegate synthesis to a subagent.

Save draft to: `outputs/.drafts/<slug>-draft.md`

Structure: Executive Summary → Key Findings (thematic) → Evidence Analysis → Disagreements and Uncertainties → Gaps and Open Questions

Sweep for unsupported claims before saving.

### Step 4 — Add Citations

Spawn the `verifier` subagent with:
- Input: `outputs/.drafts/<slug>-draft.md` plus all research notes
- Output: `outputs/.drafts/<slug>-cited.md`

Verify the cited file exists on disk before proceeding.

### Step 5 — Review

Spawn the `reviewer` subagent with:
- Input: `outputs/.drafts/<slug>-cited.md`
- Output: `outputs/.drafts/<slug>-review.md`

Read the review. Fix all FATAL issues. Fix MAJOR issues where possible.

### Step 6 — Deliver

Copy the final document to: `outputs/<slug>.md`

Write a provenance sidecar at: `outputs/<slug>.provenance.md`
Contents: date, research questions answered, sources consulted/accepted/rejected, verification status, intermediate files used.

Verify all required files exist on disk before responding to the user.

## Required Artifacts
- `outputs/.plans/<slug>.md`
- `outputs/.drafts/<slug>-draft.md`
- `outputs/.drafts/<slug>-cited.md`
- `outputs/<slug>.md`
- `outputs/<slug>.provenance.md`