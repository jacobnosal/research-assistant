Write a research paper or report on: $ARGUMENTS

Derive a slug. Do not ask for confirmation — begin immediately.

## Step 1 — Gather Evidence

Check if research notes already exist in `outputs/` or `notes/` for this topic (search by slug or keywords). If yes, use them. If no, spawn a researcher subagent to gather evidence first.

Researcher output: `outputs/.drafts/<slug>-research.md`

## Step 2 — Write Draft

Spawn the `writer` subagent with:
- Input: research notes from Step 1 (plus any existing notes found)
- Output: `outputs/.drafts/<slug>-draft.md`
- Document type: paper/report (long-form, academic structure)

Required sections:
1. Title
2. Abstract (200–300 words)
3. Introduction / Problem Statement
4. Related Work / Prior Art
5. Method / Synthesis
6. Evidence / Results
7. Limitations
8. Conclusion
9. Open Questions

## Step 3 — Add Citations

Spawn the `verifier` subagent:
- Input: `outputs/.drafts/<slug>-draft.md` + research notes
- Output: `papers/<slug>.md`

## Output
`papers/<slug>.md` (final cited paper)
