Compare these: $ARGUMENTS

The argument may be a topic ("LLM context window techniques"), a list ("GPT-4 vs Claude vs Gemini"), or a category ("Python web frameworks").

Derive a slug. Do not ask for confirmation — begin immediately.

## Step 1 — Extract Comparison Subjects and Dimensions

Identify:
1. What is being compared (list each subject)
2. What dimensions matter (features, performance, cost, limitations, use cases, etc.)

If the input is vague, infer reasonable dimensions from the domain.

## Step 2 — Research

Spawn researcher subagent(s) to gather evidence per subject. Each researcher focuses on one or two subjects.
Brief each researcher with: subject, dimensions to cover, output path.

For technical comparisons, also query arXiv/Semantic Scholar for benchmarking papers.

## Step 3 — Build Comparison

Write a structured comparison document:

```
## Overview
[Brief description of what's being compared and why]

## Comparison Matrix

| Dimension | [Subject A] | [Subject B] | [Subject C] |
|-----------|-------------|-------------|-------------|
| ...       | ...         | ...         | ...         |

## Dimension Analysis

### [Dimension 1]
[Detailed comparison with sources]

...

## Summary Scorecard
[Table: subject × overall verdict per use case]

## Strategic Takeaways
[When to use which, for whom, under what conditions]
```

Spawn verifier for citations.

## Output
`outputs/<slug>-comparison.md`
