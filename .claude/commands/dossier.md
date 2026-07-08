Produce a background dossier on: $ARGUMENTS

Derive a slug (e.g., `sam-altman-dossier` or `openai-org-dossier`). Do not ask for confirmation — begin immediately.

## Step 1 — Detect Subject Type

Determine whether the subject is a **person** or an **organization** based on the input. Use `perplexity_ask` for a quick identity resolution if ambiguous.

## Step 2 — Research

Spawn researcher subagent. Instruct it to gather:

**For a person:**
- Full biography (birth, education, career history)
- Current role, title, and affiliations
- Published work, patents, public statements, interviews
- Notable positions taken (policy, technology, business)
- Known network connections (key relationships, board seats, investments)
- Public controversies or risk indicators
- Social media / public presence

**For an organization:**
- Founding story, history, key milestones
- Leadership team (current + recent changes)
- Products and services portfolio
- Financial position (funding rounds, revenue, valuation — public data only)
- Public reputation (press coverage, analyst view, user sentiment)
- Regulatory or legal history (public filings, enforcement actions)
- Strategic direction and stated priorities
- Key partnerships and customers (named, publicly confirmed)

Sources to search: web, news archives, LinkedIn (public profiles), official websites, SEC/regulatory filings, academic publications, press releases.

Researcher output: `outputs/.drafts/<slug>-research.md`

## Step 3 — Write Dossier

Spawn the `writer` subagent.
Output: `outputs/.drafts/<slug>-draft.md`

**For a person:**
1. Identity & Current Position
2. Biography & Career History
3. Published Work & Public Statements
4. Network & Affiliations
5. Public Controversies / Risk Indicators
6. Assessment (public-information-based only)
7. Gaps & Unknowns

**For an organization:**
1. Overview & History
2. Leadership
3. Products & Services
4. Financial Position (public data only)
5. Market Position & Reputation
6. Regulatory & Legal History
7. Strategic Direction
8. Key Relationships
9. Risk Factors
10. Gaps & Unknowns

## Step 4 — Cite

Spawn the `verifier` subagent:
- Input: draft + research notes
- Output: `outputs/<slug>-dossier.md`

## Output
- `outputs/<slug>-dossier.md`
- `outputs/<slug>-dossier.provenance.md`