Produce a market landscape report for: $ARGUMENTS

Derive a slug (e.g., `enterprise-ai-market`). Do not ask for confirmation — begin immediately.

## Step 1 — Research

Use `perplexity_research` for initial landscape sweep. Then spawn researcher subagent to gather from:
- Industry analyst reports (Gartner, Forrester, IDC, McKinsey — use public summaries and press releases, not paywalled full reports)
- Market data sources (Statista public figures, company investor presentations with market size claims)
- News coverage of market dynamics
- Company filings that discuss market size/share
- Trade publications

Researcher output: `outputs/.drafts/<slug>-research.md`

## Step 2 — Write Market Landscape

Spawn the `writer` subagent.
Output: `outputs/.drafts/<slug>-draft.md`

Required sections:
1. **Market Definition & Scope** — what is included, what is excluded, how the market is segmented
2. **Market Size & Growth** — TAM/SAM if publicly available with source and date; growth rate; forecast caveats
3. **Key Players & Segments** — table of major players, their segment, estimated share if available
4. **Market Dynamics** — demand drivers, headwinds, macro factors
5. **Emerging Technologies & Trends** — what is changing the market in the next 1–3 years
6. **Regulatory Environment** — relevant regulations, pending rules, compliance requirements
7. **Notable Recent Developments** — last 12 months: M&A, major product launches, market entries/exits
8. **Strategic Implications** — what this means for buyers, investors, or participants
9. **Data Caveats** — market size figures should always note source, date, and methodology limitations
10. **Sources** (verifier builds this)

## Step 3 — Cite

Spawn the `verifier` subagent:
- Input: draft + research notes
- Output: `outputs/<slug>-market.md`

## Output
- `outputs/<slug>-market.md`
- `outputs/<slug>-market.provenance.md`
