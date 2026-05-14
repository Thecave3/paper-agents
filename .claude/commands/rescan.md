---
description: Re-scan the companion code repo after substantive changes (new experiments, new modules, new datasets) and update CLAUDE.md / paper-context.md. Tell me what changed and whether the change affects paper-plan.md.
---

The code repo has changed since the last scan. Re-run @repo-scanner to update `CLAUDE.md` and `paper-context.md`.

After the scan:

1. **Diff against the previous version** (use `git diff` on `CLAUDE.md` and `paper-context.md` if the paper repo is git-tracked, or compare manually).

2. **Report what's new:**
   - New modules / classes / interfaces in the framework
   - New experiments or evaluation scripts
   - New datasets / log directories / notebooks
   - New plottables
   - New related repos linked from the README

3. **Check the impact on `paper-plan.md`:**
   - Are any concepts now better supported (or new ones unlockable)?
   - Are any planned figures now possible that weren't before?
   - Are any prior plan entries now stale (e.g., I planned a figure from data that no longer exists)?

4. **Recommend next steps:** which agents to re-invoke. For example: "Re-run `@figure-planner` to use the new latency-sweep data in `experiments/sweep_v2/`."

Do NOT modify `paper-plan.md` automatically — surface the impact and let me decide.
