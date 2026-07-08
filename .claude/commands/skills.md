List all available research assistant commands.

Read the `.claude/commands/` directory and produce a formatted reference guide for all available slash commands.

Use Bash: `ls /path/to/.claude/commands/` to list files, then Read each file to extract the first line of description.

Output directly to the conversation (do not save to a file).

Format the output as:

---

# Research Assistant — Available Commands

## Research Commands
[Commands for academic and web research]

| Command | Arguments | Output | Description |
|---------|-----------|--------|-------------|
| `/research` | `<topic>` | `outputs/<slug>.md` | Deep multi-step research with plan confirmation. Uses sonar-deep-research for comprehensive coverage. |
| `/lit` | `<topic or author>` | `outputs/<slug>.md` | Literature review or author/lab publication-corpus survey. |
| `/review` | `<file, URL, or arXiv ID>` | `outputs/<slug>-review.md` | Critical review of a research artifact with FATAL/MAJOR/MINOR issue classification. |
| `/validate` | `<file, URL, or arXiv ID>` | `outputs/<slug>-validation.md` | Extracts all empirical claims and finds independent corroborating or contradicting sources for each. |
| `/compare` | `<topic or "A vs B vs C">` | `outputs/<slug>-comparison.md` | Structured comparison matrix across multiple subjects. |
| `/summarize` | `<file, URL, or arXiv ID>` | `outputs/<slug>-summary.md` | Tiered summarization: direct read for small sources, windowed extraction for large ones. |
| `/draft` | `<topic>` | `papers/<slug>.md` | Full paper or report draft from gathered evidence, with citations. |
| `/log` | `[context]` | `notes/<date>-<slug>.md` | Log the current research session: findings, decisions, next steps. |

## Intelligence & Document Commands
[Commands for business and competitive intelligence]

| Command | Arguments | Output | Description |
|---------|-----------|--------|-------------|
| `/brief` | `<product or service>` | `outputs/<slug>-brief.md` | Product brief: problem, audience, value prop, features, market context. |
| `/dossier` | `<person or organization>` | `outputs/<slug>-dossier.md` | Deep background file. Auto-detects person vs. org and adjusts structure. |
| `/company` | `<company name>` | `outputs/<slug>-company.md` | Company profile: products, leadership, financials (public), market position. |
| `/market` | `<market or segment>` | `outputs/<slug>-market.md` | Market landscape: players, dynamics, TAM, trends, regulatory environment. |
| `/competitive` | `<product or "A vs B">` | `outputs/<slug>-competitive.md` | Head-to-head competitive analysis with dimension matrix and scorecard. |
| `/assess` | `<technology>` | `outputs/<slug>-assess.md` | Technology assessment: maturity, use case fit, adopt/evaluate/wait/avoid recommendation. |

## Output Directories

| Directory | Contents |
|-----------|----------|
| `outputs/` | Final deliverables |
| `outputs/.plans/` | Research plans (created by `/research`) |
| `outputs/.drafts/` | Intermediate drafts |
| `papers/` | Long-form paper drafts (from `/draft`) |
| `notes/` | Session logs and scratch notes |
| `experiments/` | Runnable code and result logs |

## Subagents

These run automatically — you don't invoke them directly:

| Agent | Role |
|-------|------|
| `researcher` | Gathers primary evidence from web + academic sources |
| `writer` | Turns research notes into structured prose |
| `verifier` | Adds inline citations and verifies every source URL |
| `reviewer` | Critiques drafts for evidentiary and structural quality |

## Setup

Requires `PERPLEXITY_API_KEY` for full functionality. Export in your shell:
```bash
export PERPLEXITY_API_KEY="pplx-..."
```

---
