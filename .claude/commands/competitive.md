Produce a competitive analysis for: $ARGUMENTS

The argument may be a topic ("enterprise password managers"), a specific product ("Notion"), or an explicit list ("Notion vs Confluence vs Coda").

Derive a slug (e.g., `notion-competitive`). Do not ask for confirmation — begin immediately.

## Step 1 — Define Scope

Identify:
1. The comparison subjects (extract from input or identify top competitors if a single product is given)
2. Comparison dimensions appropriate to the category (derive from domain — e.g., for software: features, pricing, integrations, performance, UX, support, security; for services: coverage, SLA, pricing, certifications)

## Step 2 — Research

Spawn parallel researcher subagents — one per competitor (or one per 2 competitors for a large field). Each researcher covers:
- Official feature list and pricing
- Documented strengths and weaknesses
- User/analyst reviews and scores
- Known limitations, reported issues
- Target customer profile

Each researcher writes to: `outputs/.drafts/<slug>-research-<competitor>.md`

## Step 3 — Write Competitive Analysis

Spawn the `writer` subagent with all research notes.
Output: `outputs/.drafts/<slug>-draft.md`

Required structure:
1. **Competitor Overview Table**
   | Competitor | Founded | Pricing | Target | Key Strength | Key Weakness |
2. **Dimension-by-Dimension Analysis** — one subsection per dimension; compare all subjects
3. **Summary Scorecard** — matrix of competitors × use cases with fit ratings (Strong / Adequate / Weak)
4. **Strategic Takeaways** — when to choose each, for whom, under what conditions
5. **Sources** (verifier builds this)

## Step 4 — Cite

Spawn the `verifier` subagent:
- Input: draft + all research notes
- Output: `outputs/<slug>-competitive.md`

## Output
- `outputs/<slug>-competitive.md`
- `outputs/<slug>-competitive.provenance.md`
