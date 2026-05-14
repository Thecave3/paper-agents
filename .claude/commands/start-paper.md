---
description: Bootstrap a new paper project. Scans the companion code repo, sets up CLAUDE.md and paper-context.md, then hands off to paper-architect for the multi-turn elicitation.
argument-hint: <path-to-code-repo> [optional: --venue=<ieee-conf|ieee-journal|acm-conf|other> --policy=<url-footnote|double-blind|pledged>]
---

I'm bootstrapping a new paper project. The companion code repo is at: $ARGUMENTS

Here's what I need you to do, in order:

1. **Run @repo-scanner first.** Point it at the code repo path given above (the first argument). Have it produce `CLAUDE.md` and `paper-context.md` in this paper repo. If the path was ambiguous, ask me to confirm before scanning.

2. **Then run @paper-architect** to read the LaTeX skeleton in this repo (look for `main.tex`, `paper.tex`, or `sections/main.tex` — confirm with me if there are multiple candidates).

3. **paper-architect enters Round 1** of its multi-turn elicitation:
   - Ask me what concepts this paper sells (with the repo-derived suggestions as multiple-choice options)
   - Ask me the venue and length budget
   - Ask me the open-source policy
   
4. Do NOT draft any prose. The architect's job is the plan, not the paper.

5. After Round 1, summarize what's in `paper-plan.md` and ask the questions for Round 2 (section-by-section evidence mapping).

If I included flags in the arguments (`--venue=...`, `--policy=...`), pre-populate those answers and skip the corresponding question.

Continue iterating with me round by round until I say "sign off."
