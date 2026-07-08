# Research Assistant

A research-first AI assistant for Claude Code, inspired by [Feynman](https://github.com/companion-inc/feynman). Produces evidence-grounded research reports, business intelligence documents, and claim validation reports using Perplexity's live search and academic paper APIs.

## Philosophy

- **Evidence over fluency** — every claim traces to a source URL
- **Separate observation from inference** — uncertainty is stated explicitly, not smoothed away
- **No fabrication** — unsupported claims are removed, not invented; gaps are labeled as gaps
- **Structured pipeline** — researcher → writer → verifier → reviewer; file-based handoffs throughout

---

## Setup

### 1. Get a Perplexity API key

Sign up at [perplexity.ai](https://www.perplexity.ai/account/api) and create an API key.

### 2. Export the key

```bash
export PERPLEXITY_API_KEY="pplx-your-key-here"
```

Add to `~/.zshrc` or `~/.bashrc` to persist across sessions.

### 3. Open in Claude Code

```bash
cd research-assistant
claude
```

The Perplexity MCP server is configured in `.mcp.json` at the project root and starts automatically via `npx -y @perplexity-ai/mcp-server`. No additional install step needed.

---

## Commands

Run `/skills` for the full reference table. Quick overview:

### Research

| Command | Arguments | Output |
|---------|-----------|--------|
| `/research` | `<topic>` | `outputs/<slug>.md` |
| `/lit` | `<topic or author/lab>` | `outputs/<slug>.md` |
| `/review` | `<file, URL, or arXiv ID>` | `outputs/<slug>-review.md` |
| `/validate` | `<file, URL, or arXiv ID>` | `outputs/<slug>-validation.md` |
| `/compare` | `<topic or "A vs B vs C">` | `outputs/<slug>-comparison.md` |
| `/summarize` | `<file or URL>` | `outputs/<slug>-summary.md` |
| `/draft` | `<topic>` | `papers/<slug>.md` |
| `/log` | `[context]` | `notes/<date>-<slug>.md` |

### Business Intelligence

| Command | Arguments | Output |
|---------|-----------|--------|
| `/brief` | `<product or service>` | `outputs/<slug>-brief.md` |
| `/dossier` | `<person or organization>` | `outputs/<slug>-dossier.md` |
| `/company` | `<company name>` | `outputs/<slug>-company.md` |
| `/market` | `<market or segment>` | `outputs/<slug>-market.md` |
| `/competitive` | `<product or "A vs B">` | `outputs/<slug>-competitive.md` |
| `/assess` | `<technology>` | `outputs/<slug>-assess.md` |

---

## Key Commands in Detail

### `/research` — Deep Research

The most comprehensive command. Creates a plan, pauses for your confirmation, then runs parallel researcher subagents, synthesizes a draft, adds citations via the verifier, and runs a quality review before delivering the final document.

```
/research zero-knowledge proofs in distributed systems
```

**Requires confirmation** before evidence gathering begins — you review and approve the research plan first.

### `/validate` — Claim Validation

Takes any paper, report, or document and independently verifies each empirical claim. For each claim it finds:

- `SUPPORTED` — ≥1 independent source confirms the specific claim
- `CONTRADICTED` — ≥1 source directly conflicts
- `PARTIAL` — direction supported but not the specific magnitude
- `UNVERIFIED` — no independent source found

Each claim entry includes: source of claim (section/paragraph), verdict, confidence, supporting sources, conflicting sources, other sources, reasoning, and notes.

```
/validate https://arxiv.org/abs/1706.03762
/validate outputs/my-report.md
```

This is distinct from `/review` (methodology critique) — `/validate` does external evidence verification.

### `/dossier` — Background File

Auto-detects person vs. organization and structures the output accordingly. For persons: biography, career, published work, network, risk indicators. For organizations: history, leadership, products, financials (public), regulatory history, strategic direction.

```
/dossier Sam Altman
/dossier Palantir Technologies
```

---

## Output Structure

```
outputs/                 ← final deliverables
outputs/.plans/          ← research plans (created by /research)
outputs/.drafts/         ← intermediate drafts and cited drafts
papers/                  ← long-form paper drafts (from /draft)
notes/                   ← session logs (from /log)
experiments/             ← runnable code and result logs
```

Every major output gets a `.provenance.md` sidecar recording date, sources consulted/accepted/rejected, verification status, and intermediate files used.

Filenames follow a slug convention: lowercase, hyphens, ≤5 words derived from the topic. All artifacts for a workflow share the same slug prefix (e.g., `quantum-error-correction.md`, `quantum-error-correction.provenance.md`).

---

## Subagent Pipeline

Four specialized subagents run automatically behind the commands:

| Agent | Role |
|-------|------|
| `researcher` | Gathers primary evidence: Perplexity MCP + arXiv API + Semantic Scholar |
| `writer` | Turns research notes into structured prose; writes only from supplied evidence |
| `verifier` | Anchors every claim to a citation; live-fetches each URL to confirm it supports the specific claim |
| `reviewer` | Critiques drafts for evidentiary quality; classifies issues as FATAL / MAJOR / MINOR |

Subagents write to disk; the lead agent reads from disk. This file-based handoff pattern makes long sessions resumable and keeps intermediate artifacts inspectable.

Sequencing rule: verifier always runs before reviewer. They never run in the same parallel batch.

---

## Search Infrastructure

| Source | Used for | Key |
|--------|----------|-----|
| Perplexity `perplexity_research` | Comprehensive multi-step web research | `PERPLEXITY_API_KEY` |
| Perplexity `perplexity_ask` | Conversational queries with web grounding | `PERPLEXITY_API_KEY` |
| Perplexity `perplexity_search` | Quick factual lookups | `PERPLEXITY_API_KEY` |
| arXiv API | Academic paper search and metadata | None (free) |
| Semantic Scholar API | Paper search with citation counts | None (free) |
| WebFetch | Targeted URL retrieval | None |

arXiv endpoint: `https://export.arxiv.org/api/query?search_query=<query>&max_results=10`  
Semantic Scholar endpoint: `https://api.semanticscholar.org/graph/v1/paper/search?query=<query>&fields=title,authors,year,abstract,url,citationCount`

---

## Project Structure

```
.
├── CLAUDE.md                    ← system instructions: identity, tools, evidence standards
├── .mcp.json                    ← Perplexity MCP server config (project-scoped)
├── .claude/
│   ├── agents/
│   │   ├── researcher.md
│   │   ├── reviewer.md
│   │   ├── writer.md
│   │   └── verifier.md
│   └── commands/
│       ├── research.md          ← /research
│       ├── lit.md               ← /lit
│       ├── review.md            ← /review
│       ├── validate.md          ← /validate
│       ├── compare.md           ← /compare
│       ├── summarize.md         ← /summarize
│       ├── draft.md             ← /draft
│       ├── log.md               ← /log
│       ├── brief.md             ← /brief
│       ├── dossier.md           ← /dossier
│       ├── company.md           ← /company
│       ├── market.md            ← /market
│       ├── competitive.md       ← /competitive
│       ├── assess.md            ← /assess
│       └── skills.md            ← /skills
├── outputs/
├── papers/
├── notes/
└── experiments/
```
