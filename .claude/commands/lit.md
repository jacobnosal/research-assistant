Conduct a literature review on: $ARGUMENTS

Derive a slug from the topic. Do not ask for confirmation — begin immediately.

## Detect Input Type

Determine whether the input is:
- **A topic or field** (e.g., "transformer attention mechanisms", "mRNA vaccine efficacy")
- **A lab, PI, or author** (e.g., "Yoshua Bengio", "DeepMind research", "Andrej Karpathy")

## Workflow

### For topic/field inputs:

1. Use `perplexity_research` for a broad survey of the field
2. Query arXiv API and Semantic Scholar for key papers: `https://export.arxiv.org/api/query?search_query=<topic>&max_results=20&sortBy=relevance`
3. Identify: seminal papers, recent advances (last 2 years), open problems, key researchers
4. Spawn researcher subagent if breadth justifies parallel gathering

### For lab/PI/author inputs (publication-corpus review):

1. Resolve identity: full name, affiliation, Google Scholar profile, institutional page
2. Collect publication list via Semantic Scholar: `https://api.semanticscholar.org/graph/v1/author/search?query=<name>&fields=name,affiliations,paperCount,papers`
3. Save publication list to `notes/<slug>-publications.md`
4. Identify 3–5 research trajectories across the corpus
5. Identify 3–5 papers that most changed the direction of the work

### Synthesis:

Write the literature review covering:
- **State of the field / research trajectory**
- **Key papers** (title, authors, year, contribution, URL)
- **Consensus and open debates**
- **Methodological trends**
- **Gaps and future directions**

Spawn verifier for citations, then reviewer for quality check.

## Output
- Final: `outputs/<slug>.md`
- Provenance: `outputs/<slug>.provenance.md`
- For corpus reviews: `notes/<slug>-publications.md`