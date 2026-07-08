Validate the claims in this source: $ARGUMENTS

The argument is a local file path, URL, or arXiv ID pointing to a paper, report, or document whose claims should be independently verified.

Derive a slug (e.g., `attention-is-all-you-need-validation`). Do not ask for confirmation — begin immediately.

## Step 1 — Access and Extract Claims

Access the source:
- **Local file**: Read directly
- **arXiv ID**: Fetch `https://arxiv.org/abs/<id>` and `https://export.arxiv.org/api/query?id_list=<id>`
- **URL**: WebFetch the page

Read the full source. Extract all key empirical and factual claims. Focus on:
- Quantitative results (accuracy scores, benchmark numbers, speedups, percentages)
- Benchmark comparisons ("model X outperforms Y by Z%")
- Causal assertions ("method A causes improvement B")
- Dataset statistics (size, composition, split)
- Method superiority claims ("our approach achieves state-of-the-art")
- Statistical claims (p-values, confidence intervals, effect sizes)

Number each claim. Save the claim list to `outputs/.drafts/<slug>-claims.md`.

## Step 2 — Gather Evidence per Claim

For each claim (or batch of related claims), use `perplexity_research` to search for independent sources. For academic claims, also query:
- arXiv API: `https://export.arxiv.org/api/query?search_query=<topic>&max_results=10`
- Semantic Scholar: `https://api.semanticscholar.org/graph/v1/paper/search?query=<query>&fields=title,authors,year,abstract,url,citationCount`

For each claim, look for:
- **Corroboration**: other sources confirming the same finding
- **Contradiction**: sources with conflicting results or methodology critiques
- **Partial support**: sources that support the direction but not the magnitude
- **Silence**: no relevant sources found

Follow all cited URLs — do not accept Perplexity's summary alone. Use WebFetch to verify that sources actually contain the claimed information.

For large documents with many claims, spawn parallel researcher subagents (one per claim batch of 3–5 claims). Each writes to `outputs/.drafts/<slug>-evidence-<N>.md`.

## Step 3 — Adjudicate Each Claim

For each claim, assign:
- `SUPPORTED` — ≥1 independent source confirms the specific claim with comparable methodology
- `CONTRADICTED` — ≥1 independent source directly conflicts with the claim
- `PARTIAL` — sources support the direction or general finding but not the specific number or magnitude
- `UNVERIFIED` — no independent source found after thorough search

## Step 4 — Write Validation Report

Write the full validation report to `outputs/<slug>-validation.md`.

### Document Structure:

```
# Claim Validation Report: [Document Title]

**Source:** [title, authors, URL/path]
**Validated:** [date]
**Total claims examined:** N
**Summary verdict:** Well-supported / Mixed / Poorly-supported

## Summary
[2–3 sentences: overall quality of evidence support, notable patterns, key concerns]

**Claim counts:** SUPPORTED: N | CONTRADICTED: N | PARTIAL: N | UNVERIFIED: N

---

## Claim Validation Entries

---

### Claim [N]

**Claim:** [Verbatim quote or close paraphrase of the claim]

**Source of claim:** [Section name and/or page/paragraph location in the source document]

**Verdict:** SUPPORTED / CONTRADICTED / PARTIAL / UNVERIFIED

**Confidence:** High / Medium / Low

**Supporting sources:**
1. [Source title](URL) — [one sentence on how it supports this claim]
2. ...

**Conflicting sources:**
1. [Source title](URL) — [one sentence on how it conflicts]

**Other sources:**
1. [Source title](URL) — [relevant but neither clearly supports nor contradicts]

**Reasoning:** [2–4 sentences explaining how the evidence was weighed to reach the verdict. Be specific about what each source does and doesn't confirm.]

**Notes:** [Caveats, scope limitations, follow-up questions, methodological concerns]

---

[repeat for each claim]

---

## Notable Contradictions

[Expanded treatment of any CONTRADICTED claims — what the source claims, what the contradicting evidence says, and why this matters]

## Coverage Gaps

[Claims that could not be evaluated because no accessible independent sources exist on the specific topic — note search queries attempted]

## Sources Consulted

[Full numbered list of all external sources referenced during validation, with URLs]
```

## Output
- `outputs/<slug>-validation.md`
- `outputs/<slug>-validation.provenance.md`
