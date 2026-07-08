Produce a product brief for: $ARGUMENTS

Derive a slug (e.g., `anthropic-claude-brief`). Do not ask for confirmation — begin immediately.

## Step 1 — Research

Spawn researcher subagent to gather:
- Official product documentation, feature pages, pricing pages
- Launch announcements and press releases
- Independent reviews, user feedback, analyst commentary
- Competitive alternatives (name them, don't detail them yet)
- Known limitations, reported issues, roadmap hints

Researcher output: `outputs/.drafts/<slug>-research.md`

## Step 2 — Write Brief

Spawn the `writer` subagent with the research notes.
Output: `outputs/.drafts/<slug>-draft.md`

Required sections:
1. **One-Sentence Summary** — what this is, for whom, and what it does
2. **Problem Statement** — the problem or need this product addresses
3. **Target Audience** — who uses this, use cases, roles
4. **Value Proposition** — why this over alternatives; what's unique
5. **Key Features & Capabilities** — what it does (evidence-grounded, no marketing copy)
6. **Pricing & Access** — tiers, free/paid, API availability
7. **Market Context** — where this fits in the competitive landscape
8. **Competitive Landscape** — 2–4 named alternatives with brief comparison
9. **Limitations & Gaps** — known weaknesses, missing features, reported issues
10. **Unknowns** — things not determinable from available information

## Step 3 — Cite

Spawn the `verifier` subagent:
- Input: draft + research notes
- Output: `outputs/<slug>-brief.md`

## Output
- `outputs/<slug>-brief.md`
- `outputs/<slug>-brief.provenance.md`