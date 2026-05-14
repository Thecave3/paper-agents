---
description: Draft or revise a single section. Routes to the right writer agent based on the section name.
argument-hint: <section name: intro|methods|results|discussion|related|abstract>
---

Draft or revise the section named in the argument: $ARGUMENTS

Route to the right agent:

- `intro` or `introduction` → `@introduction-writer`. Drafts the Introduction with Swales three-move structure; drops the open-source footnote per the policy in `CLAUDE.md`.
- `methods` or `system` or `architecture` → `@methods-writer`. Reads the code repo for ground truth on framework details.
- `results` or `evaluation` → `@results-writer`. Reads actual data files in the companion repo. Narrates trends without interpreting.
- `discussion` or `conclusion` → `@discussion-writer`. Interprets, reasserts the concept, integrates with prior work.
- `related` or `related work` → `@related-work-writer`. Reads my own draft notes; does NOT search for new references.
- `abstract` or `title` → `@abstract-title-writer`. Refuses to run unless the body sections are substantially drafted.

Before invoking the agent:

1. Confirm the relevant section actually exists in the LaTeX skeleton (grep for `\section{...}`).
2. Read `paper-plan.md` to confirm the section's role in the contribution.
3. Then hand off.

After the section is written:

- Summarize what was written.
- List `\cite{CITE-...}` placeholders dropped (for me to resolve manually).
- Flag risks or substantive choices I should review.
