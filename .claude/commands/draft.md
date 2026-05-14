---
description: Draft the paper sections in the recommended order, using paper-plan.md and paper-context.md. Invokes the right writer agent for each section. Methods → Results → Discussion → Related Work → Introduction → Abstract+Title.
argument-hint: [optional: section name to start from, e.g. "methods" or "introduction"]
---

Time to draft. The plan is in `paper-plan.md`; the framework context is in `paper-context.md` and `CLAUDE.md`.

Recommended order — draft sections in this sequence so each one builds on the previous:

1. **Methods / System / Architecture** — `@methods-writer`. Writes directly into the LaTeX skeleton's system/architecture/methods sections. Reads the code repo for ground truth on framework details.

2. **Results / Experimental Evaluation** — `@results-writer`. Reads actual data files in the code repo. Narrates trends without interpreting. Cites the figures planned in `figures-plan.md` (or asks me to invoke `@figure-planner` first if not yet planned).

3. **Discussion** (or **Conclusion** if combined) — `@discussion-writer`. Interprets the results, reasserts the concept, integrates with prior work.

4. **Related Work** — `@related-work-writer`. **Important:** it reads my own draft notes (typically in `sections/related-notes.md` or as comments / paragraph stubs in the LaTeX file). It does NOT search for new references. If I haven't put down notes yet, the agent will ask me to.

5. **Introduction** — `@introduction-writer`. Drafts last among the body sections, after I know what was done and found. Drops the open-source footnote per the policy.

6. **Abstract + Title + Keywords** — `@abstract-title-writer`. Runs the three-part consistency check at the end. Refuses to run before the body is substantially drafted.

If the argument was provided (`$ARGUMENTS`), start from that section instead. Otherwise, start with methods and ask me to confirm before each handoff.

**Between section drafts**, summarize:
- What was written
- Which `\cite{CITE-...}` placeholders were dropped (the user will resolve these manually)
- Concrete details still TODO (e.g., "OAI commit hash", "USRP firmware version")
- Risks I flagged for the user's decision

Pause after each section. I may want to read and revise before moving on.
