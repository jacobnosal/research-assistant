Produce a technology assessment for: $ARGUMENTS

Derive a slug (e.g., `webassembly-assess`). Do not ask for confirmation — begin immediately.

## Step 1 — Research

Spawn researcher subagent to gather from:
- Academic papers (arXiv, Semantic Scholar, ACM DL public abstracts) for maturity and benchmarks
- Vendor and project documentation for capabilities
- Industry commentary and adoption surveys
- GitHub activity (stars, contributors, recent commits) for ecosystem health
- Benchmark results from independent sources
- Production case studies and post-mortems (public)

Researcher output: `outputs/.drafts/<slug>-research.md`

## Step 2 — Write Assessment

Spawn the `writer` subagent.
Output: `outputs/.drafts/<slug>-draft.md`

Required sections:
1. **Technology Overview** — what it is, what problem it solves, core mechanism
2. **Maturity & Readiness Level** — approximate TRL (1–9 scale): research concept → prototype → production → widespread adoption. Justify with evidence.
3. **Key Players & Implementations** — who builds/maintains it; major implementations
4. **Strengths** — evidence-grounded advantages
5. **Weaknesses & Limitations** — known constraints, failure modes, edge cases
6. **Use Case Fit Analysis** — table: use case × fit rating (Strong/Adequate/Poor) with reasoning
7. **Adoption Landscape** — who is using it, at what scale, in what sectors
8. **Risk Factors** — vendor lock-in, ecosystem fragility, security concerns, regulatory exposure
9. **Recommendation** — clear verdict: adopt / evaluate / wait / avoid — with conditions
10. **Sources** (verifier builds this)

## Step 3 — Cite

Spawn the `verifier` subagent:
- Input: draft + research notes
- Output: `outputs/<slug>-assess.md`

## Output
- `outputs/<slug>-assess.md`
- `outputs/<slug>-assess.provenance.md`
