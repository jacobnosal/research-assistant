Produce a company profile for: $ARGUMENTS

Derive a slug (e.g., `anthropic-company`). Do not ask for confirmation — begin immediately.

## Step 1 — Research

Spawn researcher subagent to gather from:
- Company website (About, Products, Investors, Press pages)
- Crunchbase or PitchBook (public data: funding rounds, investors, valuation if public)
- SEC filings (for public companies: 10-K, 10-Q, 8-K via EDGAR)
- Press releases and official announcements
- News coverage (last 12 months prioritized)
- LinkedIn (employee count, leadership)
- Analyst and industry commentary

Researcher output: `outputs/.drafts/<slug>-research.md`

## Step 2 — Write Profile

Spawn the `writer` subagent.
Output: `outputs/.drafts/<slug>-draft.md`

Required sections:
1. **Overview** — what the company does, founded, HQ, stage (public/private/startup)
2. **Products & Services Portfolio** — what they sell, to whom, key SKUs or platforms
3. **Leadership & Key Personnel** — CEO, CTO, key execs with brief backgrounds
4. **Financial Position** — funding history, latest valuation or revenue (public data only; label source and date explicitly)
5. **Market Position** — estimated market share, customer base, geographies
6. **Competitive Landscape** — top 3–5 direct competitors, brief positioning comparison
7. **Recent News & Developments** — last 6–12 months, significant events
8. **Strategic Outlook** — stated priorities, announced roadmap items, analyst view
9. **Risk Factors** — regulatory exposure, competitive threats, key dependencies
10. **Sources** (verifier builds this)

## Step 3 — Cite

Spawn the `verifier` subagent:
- Input: draft + research notes
- Output: `outputs/<slug>-company.md`

## Output
- `outputs/<slug>-company.md`
- `outputs/<slug>-company.provenance.md`
