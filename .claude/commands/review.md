Review this research artifact: $ARGUMENTS

The argument may be a local file path, a URL, an arXiv ID (e.g., 2301.12345), or a DOI.

Derive a slug. Do not ask for confirmation — begin immediately.

## Step 1 — Access the Artifact

- **Local file**: Read it directly
- **arXiv ID**: Fetch `https://arxiv.org/abs/<id>` with WebFetch; also try `https://export.arxiv.org/api/query?id_list=<id>` for structured metadata
- **URL**: WebFetch the page
- **DOI**: WebFetch `https://doi.org/<doi>`

Write brief evidence notes to `outputs/.drafts/<slug>-review-evidence.md` covering: what the paper/artifact claims, its methodology, its key results, and any obvious weaknesses spotted during initial read.

## Step 2 — Write Review

Spawn the `reviewer` subagent with the artifact content and evidence notes.
Output: `outputs/<slug>-review.md`

The review must include:
- **Summary Assessment** — what is this, what does it claim, overall quality
- **Strengths**
- **Critical Issues** (FATAL)
- **Major Issues** (MAJOR)
- **Minor Issues** (MINOR)
- **Reproducibility and Verification** — can the results be independently verified?
- **Inline Annotations** — quoted passages with issue labels
- **Recommendation** — Accept / Accept with revisions / Reject
- **Sources** — any external references consulted

## Output
- `outputs/.plans/<slug>-review-plan.md`
- `outputs/.drafts/<slug>-review-evidence.md`
- `outputs/<slug>-review.md`
